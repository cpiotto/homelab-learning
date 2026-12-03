# ESP32 Xiaozhi voice-driven Wi-Fi analyser — 3 December 2026

**Status:** V0.1 prototype; initial hardware and voice test passed. Graphical interface and stability validation remain outstanding.

## Objective

Extend an existing Xiaozhi voice assistant with on-demand 2.4 GHz Wi-Fi discovery, reusing the existing device rather than purchasing additional hardware. Report SSID, received signal strength, channel and authentication mode through a native MCP tool. Preserve the original firmware and existing configuration wherever possible.

## Hardware and development environment

| Item | Configuration |
|---|---|
| Board | Spotpear sp-esp32-s3-1.28-box |
| SoC | ESP32-S3 revision 0.2, dual core, 240 MHz |
| Memory | 8 MiB PSRAM, 16 MiB flash |
| Display | GC9A01, 240 × 240, SPI at 40 MHz |
| Touch controller | CST816D |
| Wireless | 2.4 GHz Wi-Fi; Bluetooth LE |
| Host | Windows, PowerShell, VS Code |
| Toolchain | ESP-IDF 6.0.1, Python 3.15.2 virtual environment, esptool 5.7.0 |
| Upstream | [Xiaozhi v2.4.2](https://github.com/78/xiaozhi-esp32/tree/v2.4.2) |
| Local source | Branch `wifi-analyzer`, upstream commit `e8d8a4010788afd60f0c8aa3b2e3d0a7bb8f02e5` |

## Architecture

```mermaid
flowchart TD
    A[Spoken request] --> B[Xiaozhi assistant service]
    B --> C[Native MCP tool on ESP32]
    C --> D[ESP-IDF Wi-Fi driver]
    D --> E[Nearby access point records]
    E --> F[JSON response: SSID, RSSI, channel, authentication]
    F --> B
    B --> G[Spoken summary]
    E -. Future .-> H[LVGL circular display]
```

The scan is performed on the ESP32 itself, not on the existing homelab MCP bridge. Voice interpretation still depends on the configured assistant service. The tool does not join discovered networks.

## Implementation and environment recovery

1. Identified hardware using esptool `flash-id`.
2. Read the entire flash into a local backup and checked its size: 16,777,216 bytes. A full restoration has not been tested.
3. Installed ESP-IDF 6.0.1 with the Installation Manager, selecting ESP32-S3 and core/IDE features.
4. Resolved PowerShell script execution restrictions using a process-scoped policy change. The generic export script searched for a nonexistent Python environment under the user profile. The actual installer-created environment was under `C:\Espressif\tools\python\v6.0.1\venv`.
5. Activated the installer-created profile and confirmed `idf.py --version` returned `ESP-IDF v6.0.1`. VS Code extension integration remained unresolved; VS Code was used for editing and the configured PowerShell for builds.
6. Cloned the upstream tag, created a local feature branch, selected the exact Spotpear target in menuconfig and built the unchanged firmware successfully.

Representative commands (Windows PowerShell):

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
. "C:\Espressif\tools\Microsoft.v6.0.1.PowerShell_profile.ps1"
idf.py --version
cd C:\esp\projects
git clone --branch v2.4.2 --depth 1 --recursive https://github.com/78/xiaozhi-esp32.git
cd xiaozhi-esp32
git switch -c wifi-analyzer
idf.py set-target esp32s3
idf.py menuconfig
idf.py build
```

The policy change applies only to the current shell; execute trusted scripts only. Select **Spotpear ESP32-S3 1.28 Box** under Xiaozhi Assistant / Target Board before building.

### Native MCP tool

The board-specific implementation is in:

`main/boards/spotpear/sp-esp32-s3-1.28-box/sp-esp32-s3-1.28-box.cc`

Added an `InitializeTools()` method and called it from the board constructor. Registered `self.wifi.scan_networks` using `McpServer::AddTool`.

The implementation checks connectivity and configuration mode, uses a mutex to prevent simultaneous calls to its own scanner, performs a blocking active scan, retrieves up to ten AP records, maps common authentication modes to readable strings, emits serial logs and returns JSON via cJSON. Driver result memory is released after retrieval. Hidden SSIDs are excluded by the scan configuration. The mutex does not coordinate scans initiated elsewhere.

Local source commit confirmed: `db757b0` — Add MCP Wi-Fi network scanner for Spotpear ESP32-S3 (132 insertions). This is a local firmware-repository commit, not a commit in this documentation repository.

## Safe deployment and rollback

Original and compiled partition tables were decoded and compared; all entries matched.

| Partition | Offset | Size |
|---|---|---|
| nvs | 0x9000 | 16 KiB |
| otadata | 0xd000 | 8 KiB |
| phy_init | 0xf000 | 4 KiB |
| ota_0 | 0x20000 | 4032 KiB |
| ota_1 | 0x410000 | 4032 KiB |
| assets | 0x800000 | 8 MiB |

OTA metadata sequence 1 indicated OTA 0 was selected initially. The custom image was written only to OTA 1, preserving the original application and avoiding writes to the shared NVS, assets and bootloader partitions. The first custom image measured 2,817,056 bytes with valid checksum and validation hash. Both firmware writes were verified by esptool.

Representative deployment commands, specific to this verified layout and COM9:

```powershell
python -m esptool --chip esp32s3 image-info .\build\xiaozhi.bin
python -m esptool --chip esp32s3 --port COM9 --baud 460800 write-flash 0x410000 .\build\xiaozhi.bin
python "$env:IDF_PATH\components\app_update\otatool.py" --port COM9 switch_ota_partition --slot 1
idf.py -p COM9 monitor
```

Recovery plan: exit the serial monitor and use the same OTA tool with `--slot 0` to select the original application. This rollback has not been exercised. It does not undo changes made to shared persistent data by a running application. The full backup is an additional recovery option, not a proven restoration.

Do not run a full `idf.py flash` for this experiment: the build's default flash plan includes the bootloader, partition table, OTA metadata and generated assets. Verify the current device, partition layout and active slot before any write.

## Troubleshooting: shared Wi-Fi scan results

**Symptom:** initial custom firmware compiled, booted and responded to voice, but reported no networks. Serial logs showed WifiStation finding a known AP and attempting to connect while already connected.

**Investigation:** searched source with Git grep and PowerShell Select-String. Located `HandleScanResult()` in the managed dependency `78__esp-wifi-connect/wifi_station.cc`. This routine calls `esp_wifi_scan_get_ap_records()` and starts connection processing. The scan-completion event handler called it unconditionally.

**Working diagnosis:** competing scan operations or result consumers were interfering with the native scanner. Retrieving AP records releases driver-owned result memory. The exact event ordering was not instrumented; a blocking scan normally does not emit the standard scan-completion event, so an overlapping asynchronous scan remains a plausible explanation.

**Correction:** copied the managed component into `local_components/esp-wifi-connect` and changed `main/idf_component.yml`:

```yaml
  78/esp-wifi-connect:
    version: "~3.2.2"
    override_path: "../local_components/esp-wifi-connect"
```

Within the existing `WIFI_EVENT_SCAN_DONE` branch, preserved the event bit update and replaced the unconditional call with:

```cpp
if (!this_->IsConnected()) {
    this_->HandleScanResult();
} else {
    ESP_LOGI(TAG, "Scan completed while connected");
}
```

This experimental guard avoids the connection manager consuming scan results while its connected state is set. It is not a complete ownership or synchronisation mechanism; disconnected races, unconsumed results and reconnection behaviour require further testing.

Rebuilt successfully, wrote the revised 2,817,120-byte image to OTA 1 and received `Hash of data verified`. The subsequent voice-driven scan returned results. The dependency correction commit was recommended but its completion has not been confirmed.

## Validation evidence

| Test | Result |
|---|---|
| Hardware identification and backup size | Pass |
| Original firmware build | Pass |
| First custom firmware build and flash verification | Pass |
| Initial voice-driven scan | Fail — no usable results |
| Corrected firmware build and flash verification | Pass |
| Corrected voice-driven scan | Initial pass — 20 APs detected, 10 returned |
| SSID, RSSI, channel and security fields | Observed |
| Strongest reported signal | -55 dBm |
| Channel distribution among returned records | 8 on channel 1, 2 on channel 11 |
| Repeated scans and automatic reconnection | Pending |
| Existing DNS, monitoring and custom animation regression tests | Pending |
| Graphical display and touch navigation | Not implemented |
| OTA rollback / full backup restoration | Not exercised |

The channel sample is limited to the ten returned APs, not all twenty discovered APs. AP counts alone do not establish channel utilisation or interference. MQTT audio packet sequence warnings were also observed; their relationship to scanning remains unknown.

No raw SSIDs, MAC addresses, credentials, device identifiers, backup images or tokens are published. Network results sent through the MCP voice workflow may be processed by the configured external assistant service.

## Lessons learned

- Establish a clean build baseline before modifying application code.
- Use logs and source inspection to distinguish compilation success from runtime correctness.
- Understand shared-resource concurrency and ownership before integrating with an existing network manager.
- Use a feature branch, incremental changes and reversible deployment.
- Distinguish signal strength, channel distribution and authentication mode from actual network performance.
- AI-assisted code generation requires human review, compilation and physical testing.

These skills transfer to IT support, networking, infrastructure, DevOps and operational change management.

## Roadmap and closure criteria

- [x] V0.1: native scan, JSON and initial voice response.
- [ ] Save the dependency correction in the local firmware Git history.
- [ ] Repeat scans and verify reconnection after a controlled interruption.
- [ ] Investigate audio sequence warnings and scan-result ownership/cleanup.
- [ ] V0.2: LVGL interface on the circular 240 × 240 display.
- [ ] V0.3: safe navigation and return to the original animated assistant.
- [ ] V1.0: regression tests for voice, animations and existing homelab tools; document limitations and recovery procedure.

The project remains a prototype until these closure tests are completed. No additional hardware or server is required for the core scanner.

## References

- [Xiaozhi upstream source, v2.4.2](https://github.com/78/xiaozhi-esp32/tree/v2.4.2)
- [ESP-IDF documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/)
- [Earlier voice-to-DNS integration](xiaozhi-esp32-mcp-dns-2026-11-22.md)
- [Earlier Prometheus integration](xiaozhi-esp32-mcp-prometheus-2026-11-26.md)

Evidence: local terminal outputs and serial-monitor observations from the 3 December 2026 lab session; this document is a case study, not a published firmware distribution.
