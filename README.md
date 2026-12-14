# Homelab Learning

## NAS V1 — client access, iOS troubleshooting and closure — 14 December 2026

- Verified representative Samba access controls, private-directory isolation and collaboration between family accounts.
- Confirmed the first scheduled 06:00 Family backup completed successfully; earlier sample and isolated container recovery tests remain documented below.
- Diagnosed iOS Files read-only behaviour and OSStatus -61 without weakening permissions; enabled `fruit streams_xattr` and successfully transferred a photo from iPhone through the NAS to Windows.
- Completed core V1 acceptance within the tested scope. Further family device onboarding, macOS validation and routine verification of the next container backup remain pending. Capacity and resilience limitations are explicitly documented.

[Read the final NAS V1 client access and troubleshooting case study](docs/nas-v1-client-access-closure-2026-12-14.md)

## NAS V1 — operational validation, recovery and monitoring — 13 December 2026

- Completed RAID 1 synchronisation, confirmed clean array and stable SMART attributes, and validated host reboot and fail-closed mount protection.
- Validated representative family SMB permissions and private-directory isolation; retired the temporary SSD share.
- Backed up CT 205 to the separate Lenovo NFS host and verified isolated restore and Samba authentication; separately tested Family data recovery with SHA-256 and numeric ownership checks.
- Implemented daily versioned rsync backups with seven-snapshot retention, mount and capacity safeguards, plus a verified host configuration archive.
- Integrated automated SMART collection, native RAID metrics, backup age and an eleven-panel Grafana dashboard into the existing monitoring stack.
- **Scope:** Core V1 operational validation complete. First scheduled family backup at 06:00 on 14 December is pending observation. Backup capacity is limited; Storage and Media are not backed up, and no off-site copy or physical RAID failover/rebuild test is claimed.

[Read the NAS V1 acceptance, backup recovery and monitoring case study](docs/nas-v1-validation-backup-monitoring-2026-12-13.md)

## NAS deployment — 12 December 2026

- Independently validated both 4 TB Seagate SkyHawk drives with full read-only surface scans and stable critical SMART counters.
- Implemented 2 TB of mirrored RAID 1 storage plus two independent 2 TB volumes using mdadm, ext4, UUID mounts and unprivileged LXC bind mounts.
- Configured systemd mount dependencies to prevent accidental SSD fallback, and authenticated Samba shares with separate personal directories and least-privilege access.
- Verified initial Windows access and selected family SMB permissions, including denied Storage access and denied Media writes.
- Recorded temperatures of 34 °C on both drives during RAID synchronisation with external cooling.
- **Scope on 12 December:** Initial implementation; RAID resync then 57.7%. See the 13 December V1 case study above for subsequent validation.

[Read the NAS deployment and family access validation case study](docs/nas-raid1-family-storage-2026-12-12.md)

## NAS service preparation — 6 December 2026

- Provisioned unprivileged Debian 13 LXC 205 `nas01` on `pve3080` using existing SSD storage and resources, without modifying the validated HDD.
- Configured authenticated Samba sharing, Linux ownership and permissions, IPv4 access rules and DHCP reservation at `192.168.1.211`.
- Validated Windows file creation, writing, server-side reading and deletion, SMB 3.1.1 with share signing, and denial of anonymous access.
- Confirmed container reboot recovery and resolved inherited locale warnings by generating both British and US UTF-8 locales without changing the host.
- **Scope:** Temporary SSD-backed service validated; permanent redundant HDD storage, host reboot recovery, encryption policy and external/IPv6 access restrictions remain outstanding.

[Read the NAS service preparation and Samba validation case study](docs/nas-samba-preparation-2026-12-06.md)

## NAS storage validation — 6 December 2026

- Resolved a USB 2.0 bottleneck by moving the dual-bay enclosure to a 5 Gbit/s UAS connection on `pve3080`.
- Investigated interrupted foreground and nohup scans; completed a read-only 4 TB surface scan using a transient systemd service in 6 h 57 min 32 s, with zero bad blocks.
- Verified stable critical SMART attributes before and after the scan; identified a mismatched supplied drive and requested replacement.
- **Scope:** One ST4000VX016 accepted for the next stage; full write integrity, dual-drive operation, redundancy and recovery remain unverified. USB SMART log access is limited.

[Read the NAS storage validation and troubleshooting case study](docs/nas-hdd-validation-2026-12-06.md)

## ESP32 Xiaozhi voice-driven Wi-Fi analyser — 3 December 2026

- Built Xiaozhi v2.4.2 for the Spotpear ESP32-S3 using ESP-IDF 6.0.1 and added a native MCP Wi-Fi scanning tool.
- Preserved the original application in OTA 0 and deployed the custom firmware to OTA 1 after comparing partition tables and checking image integrity.
- Diagnosed a shared Wi-Fi scan-result conflict, applied a local dependency override and validated an initial spoken scan (20 APs detected, 10 returned).
- **Scope:** V0.1 prototype; graphical interface, repeated scans, reconnection, regression tests and rollback validation remain outstanding.

[Read the Wi-Fi analyser implementation, troubleshooting and test evidence](docs/xiaozhi-esp32-wifi-analyzer-2026-12-03.md)

## ESP32 Xiaozhi CPU and GPU temperature monitoring — 28 November 2026

- Extended the existing FastMCP bridge with `get_desktop_status`, querying custom Windows Exporter temperature metrics through Prometheus.
- Validated CPU and GPU readings of 37 °C and 33 °C respectively, and confirmed five spoken tests including DNS and server availability regression checks.
- Reused existing hardware, monitoring infrastructure and Python dependencies.
- **Scope:** Core temperature monitoring complete; sensor freshness, desktop shutdown and failure-path tests remain outstanding.

[Read the implementation, test evidence and rollback procedure](docs/xiaozhi-esp32-mcp-desktop-2026-11-28.md)

## ESP32 Xiaozhi voice-driven Prometheus monitoring — 26 November 2026

- Extended the existing FastMCP bridge on `ansible01` with a read-only `check_servers` tool using Python's standard library and the Prometheus HTTP API.
- Validated all seven returned scrape targets (7/7 UP), restarted the existing systemd service and confirmed spoken availability, target inventory and DNS regression checks.
- No new hardware, firmware changes or additional services were required.
- **Scope:** Core integration complete; failed-scrape simulation, missing targets and reboot recovery remain unverified.

[Read the implementation, validation evidence and rollback procedure](docs/xiaozhi-esp32-mcp-prometheus-2026-11-26.md)

## Shared local AI on the home LAN — 23 November 2026

- Extended an existing Windows Ollama + Docker Open WebUI installation from localhost-only access to a **MacBook client on the trusted home LAN** by changing the published web port to `0.0.0.0:3000->8080/tcp`.
- Preserved the `open-webui` named data volume, host-to-Ollama mapping and existing models; created a separate user account with self-registration disabled again after setup.
- Built a `Business & Personal Assistant` custom profile using the existing Qwen3.5 9B base model, with Business Management / British English study guidance and a read-only user permission.
- Diagnosed and resolved short prompts failing because the effective context was set to approximately 2K tokens. The MacBook user confirmed the assistant responded successfully after the context adjustment.
- **Scope:** Core remote-browser chat validated. Firewall scope, restricted-profile visibility, Piper TTS's `ai-voice` Docker network after container recreation, and reboot recovery remain explicitly unverified.

[Read the shared local AI access and custom assistant case study](docs/local-ai-family-lan-access-2026-11-23.md)

## ESP32 Xiaozhi voice-to-BIND9 MCP integration — 22 November 2026

- Connected an existing ESP32-S3 Xiaozhi voice assistant to the homelab through an authenticated WebSocket/MCP bridge, **without changing the firmware or voice settings**.
- Reused Debian 13 LXC 202 `ansible01` on `pve3080b`, with isolated Python 3.13 dependencies and a read-only `check_dns` tool querying BIND9 at `192.168.1.195`.
- Verified direct DNS resolution, MCP tool discovery, an actual voice-triggered `CallToolRequest`, and a spoken reply from the device.
- Installed the bridge as a restricted `systemd` service; confirmed it reconnected and answered again after a service restart; automatic service startup is enabled.
- **Scope:** Version 1 functionally complete. Full LXC reboot recovery and long-term connection stability have not yet been tested; no MCP tokens or passwords are included.

[Read the Xiaozhi ESP32 MCP integration case study](docs/xiaozhi-esp32-mcp-dns-2026-11-22.md) · [Python MCP tool](examples/xiaozhi-mcp/check_dns.py) · [systemd unit](examples/xiaozhi-mcp/xiaozhi-mcp.service)

## Local AI Technical Assistant model evaluation — 5 November 2026

- Configured a Brazilian-Portuguese troubleshooting assistant in Open WebUI using existing Ollama infrastructure and a strict one-read-only-command-at-a-time system prompt.
- Compared Qwen 3.5 9B, Gemma 4 12B and DeepSeek R1 8B on the same Windows/BIND9 DNS scenario; DeepSeek also passed initial Docker and Debian networking scenarios.
- Selected `deepseek-r1:8b` as the **provisional** model, with three successful first-step tests. Full multi-turn diagnostic reliability and controlled performance benchmarks remain unverified.
- Documented reproducible setup, complete prompt, observed results, technical caveats, safety considerations and closure criteria.

[Read the local AI troubleshooting assistant evaluation](docs/local-ai-technical-assistant-model-evaluation-2026-11-05.md)

## Offline Brazilian Portuguese voice assistant — 4 November 2026

- Built an entirely local microphone-to-voice workflow on the existing MSI workstation using Open WebUI, Ollama `gemma4:12b`, Whisper `base` and Piper TTS (`pt_BR-faber-medium`).
- Integrated Docker Desktop / WSL 2 containers over the internal `ai-voice` network, reusing Ollama on Windows and keeping the web interface restricted to localhost.
- Troubleshot English-accented browser speech, Windows language capability detection and an initial Speech-to-Text / Text-to-Speech configuration mix-up.
- **Validation:** confirmed accurate spoken Portuguese input, Brazilian Portuguese voice output, and a complete voice conversation with the workstation disconnected from the Internet.
- **Scope:** Version 1 completed; mobile/ESP32 access, cold-start testing and remote access remain optional future work.

[Offline voice assistant: architecture, reproducible configuration, tests, troubleshooting and closure](docs/local-ai-voice-assistant-2026-11-04.md)

## Local AI inference and Python Ollama API integration — 3 November 2026

- Ran Qwen 3.5 9B and Gemma 4 12B locally on an MSI Windows workstation with an NVIDIA RTX 4070 Ti, verifying GPU model placement and collecting system-wide VRAM and response timings.
- Compared practical Linux troubleshooting and short-answer tasks, identifying loading/caching effects and the limitations of model-generated technical advice.
- Tested Ollama's localhost HTTP API from PowerShell, then built two standard-library Python examples: single-prompt inference and multi-turn chat with session-only context.
- Validated the multi-turn client by recalling `dns01` from a previous user message. No cloud API, new Proxmox service or additional hardware was required.
- **Scope:** local inference and Python API prototype completed; persistent memory, speech and ESP32 integration remain future work.

[Local AI inference and Ollama API integration: tests, code and lessons learned](docs/local-ai-ollama-python-2026-11-03.md)

## DNS integration validation completed on MSI — 2 November 2026

- Confirmed that the Windows MSI Ethernet interface uses AdGuard Home for both IPv4 and IPv6 DNS.
- Verified filtered answers (`0.0.0.0` and `::`) using explicit and automatic DNS queries, plus real blocked queries in AdGuard's Query Log.
- Verified `pve.home.arpa -> 192.168.1.164` through AdGuard, including when Windows automatically selected the IPv6 resolver.
- Confirmed the configured conditional upstream `[/home.arpa/]192.168.1.195` for BIND9 and the Quad9 DNS-over-HTTPS external upstream.
- **Scope:** MSI client validation completed; an individual upstream query was not traced to BIND9 and network-wide filtering is **not** claimed. Router EE IPv6 DNS distribution and private reverse-DNS behaviour remain documented limitations.

[AdGuard Home + BIND9 integration: validation evidence, results and closure](docs/adguard-bind9-integration.md)


This repository documents my practical learning journey with Linux, networking, virtualization, containers, monitoring, troubleshooting and server administration.

## Rack migration DNS incident recovery — 28 October 2026

- Restored name resolution after relocating Proxmox nodes into a rack: isolated a non-started AdGuard Home container (CT 204) and a separate Ethernet cable speed fault.
- Replaced the MSI patch cable and verified the negotiated link increased from **100 Mbps to 1 Gbps**.
- Recovered AdGuard Home on `pve3080b`, enabled `onboot: 1`, and validated IPv4/IPv6 DNS, filtered responses and the query log.
- Configured the MSI Ethernet DNS to use AdGuard Home; documented ISP IPv6 renumbering and unverified upstream/boot behaviour as follow-ups.

[Read the rack migration and DNS incident recovery case study](docs/rack-migration-dns-incident-2026-10-28.md)

## Windows workstation monitoring — 27 October 2026

- Integrated the MSI `PiottoDesktop` (Windows) into the existing Prometheus and Grafana stack using Windows Exporter v0.32.0.
- Diagnosed a Tailscale subnet-route preference and restored direct local Wi-Fi routing to `monitor01`.
- Validated TCP connectivity, exporter HTTP 200, the scoped inbound firewall rule and Prometheus target health (**7/7 UP**).
- Repaired YAML indentation and a stale Docker single-file bind mount without replacing the monitoring data volume.
- Imported and adapted Grafana Windows Exporter dashboard 24390; corrected CPU utilisation queries and excluded recovery partitions from main storage panels.
- Documented validation evidence, security caveats, known limitations and next steps.

[Windows workstation monitoring case study](docs/windows-workstation-monitoring-2026-10-27.md)

## Remote VPN security validation — 26 October 2026

- Replaced the unrestricted Tailscale `Allow all` grant with owner-account grants for own tailnet devices and the `192.168.1.0/24` subnet.
- Verified the new policy preview and preserved a local rollback copy before applying it.
- Confirmed remote Proxmox access from Windows over an iPhone mobile hotspot using `Test-NetConnection` and the web interface.
- Future work: approve new devices explicitly, narrow management ports, and test denied access.

[Detailed Tailscale VPN deployment and policy hardening notes](docs/tailscale-vpn-remote-access-2026-10-17.md)

## Latest validated work — 13–14 October 2026

- Extended Ansible management to `dns01` and `monitor01` in separate inventory groups.
- Validated BIND forward/reverse resolution and applied DNS server package updates.
- Updated Docker/containerd and other system packages on `monitor01`; verified application health and all six returned Prometheus scrape targets.
- Created and validated reusable monitoring health and maintenance playbooks, including check-mode handling.
- Added Lenovo NFS storage to `pve3080`; completed an off-host backup of CT 200.
- Enabled a daily 04:00 stop-mode backup with ZSTD compression and `keep-last=7`.
- Restored the archive as isolated CT 203, verified all three applications locally and shut down the test copy.
- Recovery validation covered startup and basic application health; detailed historical data and dashboard contents were not audited.

[Illustrated learning review in Portuguese: what we did, why and how it supports IT skills](docs/homelab-learning-review-2026-10-13-14.md)

## Lab Hardware

### PVE-01 - Lenovo ThinkCentre V520s

- Intel Core i5-7400
- 32 GB DDR4 RAM (4 x 8 GB, running at 2400 MT/s)
- NVIDIA Quadro P1000 4 GB installed and reserved for future PCIe passthrough labs
- Proxmox VE 9.2.21
- Running kernel: `7.0.14-20-pve`
- Samsung SSD 830 256 GB SATA system disk
- Samsung PM991a 256 GB NVMe as `nvme-storage` for VMs/LXC
- Samsung MZ7LN256HCHP 256 GB SATA as `backup-storage`
- Virtualization and storage lab node
- Management address: `192.168.1.164:8006`

### PVE-02 - Dell OptiPlex 3090 Micro

- Intel Core i5-10500T
- 6 cores / 12 threads
- 16 GB RAM
- Proxmox VE 9.2.21
- Running kernel: `7.0.14-20-pve`
- Secondary virtualization and infrastructure lab node
- Hostname: `pve3090`
- Static management address: `192.168.1.165:8006`
- Samsung SSD 840 Series 120 GB SATA system disk
- NVMe/Kioxia storage detection retained as a future troubleshooting task

### PVE-03 - Dell OptiPlex 3080 Micro

- Intel Core i5-10500T
- 6 cores / 12 threads
- 16 GB DDR4-2666 RAM (2 x 8 GB)
- Proxmox VE 9.2.21
- Running kernel: `7.0.14-20-pve`
- Samsung MZ7LN256HCHP 256 GB SATA system disk
- Hostname: `pve3080`
- FQDN: `pve3080.home.arpa`
- Static management address: `192.168.1.166:8006`
- Realtek Gigabit Ethernet at 1 Gb/s full duplex
- Infrastructure / monitoring node
- Hosts LXC 200 `monitor01` for Prometheus, Grafana and Uptime Kuma
- Hosts LXC 201 `dns01` for BIND9 internal DNS
- Hosts LXC 205 `nas01` for authenticated Samba storage (hybrid RAID 1 and independent volumes)

### Additional node - Dell OptiPlex 3080 Micro (`pve3080b`)

- Intel Core i5-10500T
- 16 GB DDR4-2666 RAM (2 x 8 GB)
- Proxmox VE 9.2.21
- Running kernel: `7.0.14-20-pve`
- SATA SSD system disk
- Hostname: `pve3080b`
- Static management address: `192.168.1.167:8006`
- Baseline audit completed on 6 October 2026
- Clean node reserved for testing, security and automation workloads

### Network switch

- TP-Link 8-port Ethernet switch
- Used as the central wired connection point for the homelab nodes
- Port 1: uplink to the wall/network connection
- Port 2: Dell OptiPlex 3090 (`pve3090`)
- Port 3: Lenovo ThinkCentre V520s (`pve`)
- Port 4: Dell OptiPlex 3080
- Remaining ports reserved for additional homelab devices

## Technologies

- Proxmox VE
- Debian Linux
- Ubuntu Server
- Virtual machines
- LXC Containers
- Docker
- Docker Compose
- Portainer
- Uptime Kuma
- Prometheus
- PromQL
- Grafana
- Node Exporter
- SSH / OpenSSH
- QEMU Guest Agent
- Linux administration
- Networking
- DHCP and DHCP reservations
- Static addressing
- Linux bridges
- Routing and default gateways
- DNS troubleshooting
- BIND9
- Authoritative and recursive DNS
- Forward and reverse DNS zones
- DNS A and PTR records
- `dig` / `nslookup`
- EXT4 / LVM
- SMART / NVMe diagnostics
- SATA / NVMe storage troubleshooting
- APT repository management
- Monitoring
- Infrastructure troubleshooting
- Ansible
- Infrastructure automation
- Configuration management
- Idempotent playbooks

## Current Architecture

```text
Home Network
├── PVE-01 - Lenovo ThinkCentre V520s
│   └── Proxmox VE 9.2.21 - 192.168.1.164
│       ├── 32 GB DDR4 RAM
│       ├── Quadro P1000 4 GB - reserved for future PCIe passthrough
│       ├── Samsung SSD 830 256 GB SATA - Proxmox system disk
│       ├── nvme-storage - Samsung PM991a 256 GB NVMe
│       │   └── LVM-thin storage for new VMs/LXC
│       ├── backup-storage - Samsung MZ7LN256HCHP 256 GB SATA
│       │   └── EXT4 mounted at /mnt/pve-backup
│       └── docker01 - old LXC removed; monitoring rebuilt separately on pve3080
│
├── PVE-02 - Dell OptiPlex 3090 Micro
│   └── Proxmox VE 9.2.21 - 192.168.1.165
│       ├── Samsung SSD 840 Series 120 GB SATA system disk
│       ├── VM 100 - ubuntu-server
│       │   └── Ubuntu Server - 192.168.1.106
│       │       ├── 2 vCPU / 2 GB RAM / 20 GiB disk
│       │       ├── QEMU Guest Agent
│       │       └── Start at boot
│       ├── VM 101 - ubuntu-server-01
│       │   └── Ubuntu Server - 192.168.1.111
│       │       ├── 2 vCPU / 2 GB RAM / 32 GiB disk
│       │       ├── QEMU Guest Agent
│       │       └── Start at boot
│       └── lenovo-backup - NFS 4.2 remote backup storage
│           └── 192.168.1.164:/mnt/pve-backup
│
├── PVE-03 - Dell OptiPlex 3080 Micro
│   └── pve3080 - Proxmox VE 9.2.21 - 192.168.1.166
│       ├── Samsung MZ7LN256HCHP 256 GB SATA system disk
│       ├── local + local-lvm storage
│       ├── LXC 200 - monitor01 - 192.168.1.238
│       │   ├── Debian 13
│       │   ├── Docker + Docker Compose
│       │   ├── Uptime Kuma - port 3001
│       │   ├── Grafana - port 3000
│       │   └── Prometheus - port 9090
│       ├── LXC 201 - dns01 - 192.168.1.195
│       │   ├── Debian 13
│       │   ├── BIND9 - port 53
│       │   └── Node Exporter - port 9100
│       └── LXC 205 - nas01 - 192.168.1.211
│           ├── Debian 13 / authenticated Samba
│           ├── Family and Personal - 2 TB RAID 1
│           ├── Storage and Media - two independent 2 TB volumes
│           └── Separate Lenovo NFS backups (rootfs and Family data)
│
└── Additional node - Dell OptiPlex 3080 Micro
    └── pve3080b - Proxmox VE 9.2.21 - 192.168.1.167
        ├── 16 GB DDR4-2666 RAM
        └── LXC 202 - ansible01 - 192.168.1.121
            ├── Debian 13
            ├── Ansible Core 2.19.11
            └── Automation controller for Linux lab targets
```

## Network

> The addresses below are private RFC1918 LAN addresses. They are not publicly routable Internet addresses.

### Physical topology

A TP-Link 8-port Ethernet switch was added as the central wired connection point for the homelab. This makes the physical layout easier to expand and keeps the Proxmox nodes on the same LAN segment.

| Switch port | Connection |
| --- | --- |
| 1 | Uplink to wall / home network |
| 2 | Dell OptiPlex 3090 - `pve3090` |
| 3 | Lenovo ThinkCentre V520s - `pve` |
| 4 | Dell OptiPlex 3080 - `pve3080` |
| 5-8 | Available for future homelab devices |

The switch is currently unmanaged, so VLANs, port isolation and other Layer 2 features are not configured on the switch itself.

| Service / Node | Address / Port | Purpose |
| --- | --- | --- |
| PVE-01 - Lenovo V520s | `192.168.1.164:8006` | Primary Proxmox management |
| PVE-02 - OptiPlex 3090 | `192.168.1.165:8006` | Secondary Proxmox management |
| PVE-03 - OptiPlex 3080 | `192.168.1.166:8006` | Infrastructure / learning Proxmox node |
| pve3080b - OptiPlex 3080 | `192.168.1.167:8006` | Additional Proxmox management |
| ubuntu-server | `192.168.1.106` | Ubuntu Server VM 100 on PVE-02 |
| ubuntu-server-01 | `192.168.1.111` | Ubuntu Server VM 101 on PVE-02 |
| monitor01 | `192.168.1.238` | Debian 13 monitoring LXC on PVE-03 |
| Grafana | `192.168.1.238:3000` | Monitoring dashboard |
| Uptime Kuma | `192.168.1.238:3001` | Availability monitoring |
| Prometheus | `192.168.1.238:9090` | Metrics collection and time-series database |
| dns01 | `192.168.1.195:53` | BIND9 internal DNS |
| ansible01 | `192.168.1.121` | Debian 13 Ansible automation controller on pve3080b |
| SSH - ubuntu-server | `192.168.1.106:22` | Remote Ubuntu administration |

The previous `docker01` LXC used a router DHCP reservation at `192.168.1.101`. Its old storage was removed on 23 September 2026 and a clean rebuild is planned.

The `ubuntu-server` VM also uses DHCP with a router reservation. The router maps MAC address `BC:24:11:47:01:A7` to `192.168.1.106`, so the guest keeps a predictable address while Netplan remains DHCP-based.

The Proxmox nodes currently use the LAN gateway at `192.168.1.254`. A dedicated internal DNS server, `dns01` at `192.168.1.195`, is now being tested on selected clients before any router-wide DNS change.

The OptiPlex Proxmox node uses a static address configured directly on the Proxmox bridge `vmbr0`:

```text
address 192.168.1.165/24
gateway 192.168.1.254
bridge-ports nic0
```

The physical interface `nic0` is attached to `vmbr0`. The bridge carries the Proxmox management address and also provides LAN access to VM 100 through its VirtIO network adapter.

## Proxmox Nodes

### PVE-01 - Lenovo V520s

On 23 September 2026 the Lenovo storage layout was reorganised. The existing Samsung SSD 830 SATA disk remains the Proxmox system disk. A Samsung PM991a 256 GB NVMe was repurposed as `nvme-storage` for new VMs and LXC containers, and a Samsung MZ7LN256HCHP 256 GB SATA SSD was configured as EXT4 `backup-storage` mounted at `/mnt/pve-backup`.

The backup SSD passed its extended SMART self-test, but its approximately 66,065 power-on hours were documented as a limitation, so it is treated as secondary lab storage rather than the sole copy of important data.

The old LXC 100 / `docker01` workload was stopped and its orphaned `local-lvm:vm-100-disk-0` volume was removed. A clean rebuild of `docker01` is planned.

The node uses the Proxmox `pve-no-subscription` repository and was updated to Proxmox VE 9.2.20 with kernel `7.0.14-17-pve` on 15 September 2026.

On 1 October 2026, `backup-storage` was also exported over NFS specifically to `pve3090` at `192.168.1.165`. The export is used as an off-host secondary backup target for the Ubuntu VMs on PVE-02.

On 8 October 2026, the Lenovo was upgraded to 32 GB DDR4 using four 8 GB DIMMs. All modules were detected correctly and operate at a common 2400 MT/s. The installed Quadro P1000 4 GB was also confirmed on PCIe. It is reserved for a future GPU passthrough lab rather than requiring the proprietary NVIDIA driver on the Proxmox host. After the upgrade, all Proxmox storages and the NFS backup export were revalidated as active.

### PVE-02 - Dell OptiPlex 3090

The second Proxmox node was added to expand the lab and provide another system for virtualization, networking and infrastructure troubleshooting.

During the initial setup, the node experienced a storage/filesystem incident where EXT4 remounted the root filesystem read-only. The troubleshooting process included:

- ICMP connectivity testing
- TCP port testing with `Test-NetConnection`
- SSH verbose diagnostics
- Direct HTTPS testing with `curl`
- Local console investigation
- LVM / EXT4 filesystem identification
- SMART/NVMe health checks
- Kernel log analysis with `dmesg`
- NVMe bridge/cable troubleshooting
- Static Proxmox network verification

A later storage session tested a Samsung SATA SSD and a Kioxia NVMe device. Linux successfully detected and booted Proxmox from the Samsung SSD 840 Series SATA drive, while the Kioxia NVMe device was not detected. BIOS and boot settings were investigated, including the observed `RAID On` storage mode. The working SATA configuration was kept as the known-good system disk rather than risking the stable installation with unnecessary controller-mode changes.

On 15 September 2026, the node was used for a practical networking and maintenance session. The LAN connection between PVE-01 and PVE-02 was verified with ICMP and SSH. A wrong default gateway (`192.168.1.1`) and DNS resolver (`192.168.1.1`) were identified on PVE-02 by comparing its configuration with the working Lenovo node. Both were corrected to `192.168.1.254`. Internet access, DNS resolution and APT were then validated independently.

The Enterprise PVE and unused Ceph Enterprise repositories were disabled on PVE-02, the `pve-no-subscription` repository was configured, and a simulated full upgrade was reviewed before applying updates. On 1 October 2026, the node was updated again to Proxmox VE 9.2.21 with kernel `7.0.14-20-pve`.

Later the same day, PVE-02 received its first full virtual machine: `VM 100 - ubuntu-server`. Ubuntu Server 24.04.5 LTS was installed with 2 vCPU, 2 GB RAM and a 20 GiB virtual disk on `local-lvm`. Its VirtIO network adapter is attached to `vmbr0`, giving the guest direct access to the home LAN at reserved address `192.168.1.106`. OpenSSH and the QEMU Guest Agent were enabled and tested, the VM was configured to start automatically with the host, and a reboot test confirmed that networking, SSH and guest-agent integration return correctly.

PVE-02 now also runs `VM 101 - ubuntu-server-01` with 2 vCPU, 2 GB RAM, a 32 GiB virtual disk, QEMU Guest Agent integration and address `192.168.1.111`. Both VMs are configured to start automatically.

On 10 October 2026, both Ubuntu VMs were checked through Ansible for pending reboots after a kernel update. They were still running kernel `6.8.0-142-generic` while `6.8.0-146-generic` was installed. The VMs were rebooted one at a time through the Ansible `reboot` module, validated after each restart, and confirmed on kernel `6.8.0-146-generic` with no remaining reboot requirement.

On 13 October 2026, a reusable `maintenance.yml` operational playbook was created and validated. It refreshes APT metadata, applies package upgrades, checks for reboot requirements, reboots sequentially with `serial: 1`, validates the running kernel and prints a maintenance summary. During the first real run, both Ubuntu VMs were upgraded from kernel `6.8.0-146-generic` to `6.8.0-147-generic`, rebooted safely and confirmed with no remaining updates or reboot requirement.

On 1 October 2026, PVE-02 received a full maintenance audit. The Samsung SSD 840 Series 120 GB system disk passed SMART health and self-test checks, CPU temperatures were approximately 28-32°C, the host had about 11 GiB RAM available, and a high guest RX-drop counter was investigated across the physical NIC, TAP, VirtIO and Linux protocol layers. No meaningful packet loss was found.

The Lenovo `backup-storage` disk was then added to PVE-02 as NFS storage named `lenovo-backup`. Manual snapshot backups of VM 100 and VM 101 completed successfully and both archives passed `zstd -t` integrity tests. A daily 03:00 Proxmox backup job now protects both VMs using Zstandard compression, `keep-last=7` retention and repeat-missed scheduling.

Full troubleshooting and maintenance notes are available here:

- [PVE-02 / OptiPlex 3090 troubleshooting](docs/pve3090-troubleshooting.md)
- [PVE-02 storage troubleshooting - 14 September 2026](docs/pve3090-storage-troubleshooting-2026-09-14.md)
- [Network and Proxmox maintenance - 15 September 2026](docs/network-maintenance-2026-09-15.md)
- [First Ubuntu Server VM on PVE-02 - 15 September 2026](docs/first-vm-ubuntu-server-2026-09-15.md)
- [Lenovo V520s storage upgrade and cleanup - 23 September 2026](docs/lenovo-storage-upgrade-2026-09-23.md)
- [Homelab maintenance and automated backups - 1 October 2026](docs/homelab-maintenance-2026-10-01.md)
- [PVE-03 / OptiPlex 3080 baseline audit - 3 October 2026](docs/pve3080-audit-2026-10-03.md)
- [PVE-04 / OptiPlex 3080 baseline audit - 6 October 2026](docs/pve3080b-audit-2026-10-06.md)
- [Central homelab monitoring stack - 6 October 2026](docs/monitoring-stack-2026-10-06.md)
- [Internal DNS infrastructure - 7 October 2026](docs/dns-infrastructure-2026-10-07.md)
- [Homelab hardware upgrades - 8 October 2026](docs/hardware-upgrades-2026-10-08.md)
- [Ansible automation lab - 8 October 2026](docs/ansible-automation-2026-10-08.md)
- [Ansible multi-host management - 9 October 2026](docs/ansible-automation-2026-10-09.md)
- [Ansible conditions and rolling maintenance - 10 October 2026](docs/ansible-automation-2026-10-10.md)
- [Ansible operational maintenance - 13 October 2026](docs/ansible-maintenance-2026-10-13.md)

### PVE-03 - Dell OptiPlex 3080

On 3 October 2026, `pve3080` received a full baseline audit before deploying any workloads. The node was upgraded from Proxmox VE 9.2.20 / kernel `7.0.14-19-pve` to Proxmox VE 9.2.21 / kernel `7.0.14-20-pve`, then rebooted and verified.

The audit covered CPU topology and temperatures, memory and swap, LVM and Proxmox storage, SSD SMART health, filesystem capacity and inodes, networking, DNS, link negotiation, hostname/FQDN resolution, NTP, Proxmox services, current-boot logs, cluster state, firewall state, scheduled jobs, PCI devices and USB devices.

The Realtek Ethernet interface was confirmed at 1 Gb/s full duplex, with `vmbr0` providing the static management address `192.168.1.166/24` and gateway `192.168.1.254`. Internet connectivity and DNS resolution were validated independently.

A stale `iface nic1 inet manual` entry was also identified in `/etc/network/interfaces`. The nonexistent interface was checked for dependencies, the network configuration was backed up, the unused line was removed, and the change was verified with `diff -u`.

On 6 October 2026, `pve3080` received its first infrastructure workload: unprivileged LXC 200 `monitor01`. The Debian 13 container runs Docker and Docker Compose with Uptime Kuma, Prometheus and Grafana. Node Exporter was installed on all four Proxmox hosts, allowing Prometheus to collect host metrics and Grafana to display CPU, RAM, disk, load, physical NIC traffic and current host status.

The monitoring container uses a router-reserved address at `192.168.1.238` and starts automatically with the host.

On 7 October 2026, `pve3080` also received LXC 201 `dns01`, a dedicated Debian 13 BIND9 server at `192.168.1.195`. It is authoritative for the internal `home.arpa` zone, provides reverse DNS for the homelab IPv4 subnet, resolves external Internet names, and is monitored through Node Exporter, Prometheus, Grafana and Uptime Kuma.

The DNS service was validated from Proxmox and Windows clients before any router-wide DNS change. Internal service names such as `grafana.home.arpa` now resolve successfully.

Full notes:

- [PVE-03 / OptiPlex 3080 baseline audit - 3 October 2026](docs/pve3080-audit-2026-10-03.md)
- [Central homelab monitoring stack - 6 October 2026](docs/monitoring-stack-2026-10-06.md)
- [Internal DNS infrastructure - 7 October 2026](docs/dns-infrastructure-2026-10-07.md)

### PVE-04 - Dell OptiPlex 3080 (`pve3080b`)

On 6 October 2026, `pve3080b` received a full baseline audit. The node was verified on Proxmox VE 9.2.21 / kernel `7.0.14-20-pve`, with an Intel Core i5-10500T, 8 GB DDR4-2666 RAM and a 256 GB SATA SSD.

On 8 October 2026, memory was upgraded to 16 GB using two 8 GB DDR4 modules. Both DIMMs were detected correctly and run at 2666 MT/s, giving the node additional headroom for its planned automation, security and testing role.

Later the same day, `pve3080b` received LXC 202 `ansible01`, a dedicated Debian 13 automation controller at `192.168.1.121`. Ansible Core 2.19.11 was installed, SSH key authentication was configured to VM 100 `ubuntu-server`, and the first inventory, ad-hoc command and YAML playbooks were tested successfully. The lab also demonstrated `become`, remote command execution and Ansible idempotence.

On 9 October 2026, VM 101 `ubuntu-server-01` was added as a second managed host. The inventory was reorganised with `group_vars`, both VMs were audited with Ansible Facts, incorrect `unbuntu-*` hostnames were corrected safely with backups, a reusable Ubuntu package baseline was applied, and `notify`/handler behaviour was demonstrated with the `cron` service.

On 10 October 2026, Ansible conditional execution was extended with `when`, facts, `stat` and `register`. A reboot-detection workflow identified a pending kernel reboot on both Ubuntu VMs, which were then restarted and validated one at a time. A reusable `rolling-reboot.yml` playbook was created with `serial: 1` so future maintenance can process managed Ubuntu systems sequentially and only reboot hosts that actually require it.

On 13 October 2026, the automation work moved from concept demonstrations into operational maintenance. A reusable `maintenance.yml` playbook was created, dry-run tested with `--check`, improved so read-only kernel commands run during check mode, and then used to update both managed Ubuntu VMs safely. The playbook upgraded packages, handled required reboots sequentially and validated the systems after returning online.

The audit covered CPU and temperatures, memory, storage, SMART, networking, DNS, NTP, Proxmox services, logs, firewall state, scheduled jobs and firmware information. The node was healthy enough for continued lab use and remains intentionally clean for future testing, security and automation work.

Full audit notes:

- [PVE-04 / OptiPlex 3080 baseline audit - 6 October 2026](docs/pve3080b-audit-2026-10-06.md)
- [Homelab hardware upgrades - 8 October 2026](docs/hardware-upgrades-2026-10-08.md)
- [Ansible automation lab - 8 October 2026](docs/ansible-automation-2026-10-08.md)

## Monitoring Services

Monitoring services are now hosted in Debian 13 LXC 200 `monitor01` on `pve3080`.

### Uptime Kuma

Uptime Kuma 2 runs in Docker Compose with persistent storage and automatic restart.

It monitors the availability of all four Proxmox hosts plus `dns01`.

A dedicated DNS monitor also queries `pve.home.arpa` through `dns01` and verifies that the returned A record is `192.168.1.164`. This validates the DNS service itself rather than only host reachability.

### Prometheus

Prometheus runs in Docker and scrapes Node Exporter on all four Proxmox hosts plus `dns01` every 15 seconds.

It stores the time-series data used by Grafana.

### Grafana

Grafana runs in Docker and uses Prometheus as its data source.

The `Homelab Piotto - Monitoring` dashboard currently shows:

- CPU usage
- RAM usage
- root filesystem usage
- normalised system load
- physical NIC download
- physical NIC upload
- current host UP/DOWN state

### Portainer

Portainer was used in the earlier `docker01` environment. It has not yet been redeployed in `monitor01`.

## Internal DNS

For the validated MSI Ethernet client, AdGuard Home runs in LXC 204 `adguard01` on `pve3080b` at `192.168.1.129` and performs DNS filtering. BIND9 in LXC 201 `dns01` on `pve3080` at `192.168.1.195` provides the internal `home.arpa` zone. The specific AdGuard-to-BIND9 forwarding path remains a follow-up validation; see the [28 October DNS recovery case study](docs/rack-migration-dns-incident-2026-10-28.md).

- DNS server: `192.168.1.195`
- internal zone: `home.arpa`
- reverse zone: `1.168.192.in-addr.arpa`
- authoritative records for homelab hosts and services
- recursive resolution for Internet names
- A and PTR records
- monitored by Prometheus/Grafana and Uptime Kuma
- tested from a Windows client over IPv4 and IPv6

Examples:

```text
pve.home.arpa       -> 192.168.1.164
pve3090.home.arpa   -> 192.168.1.165
grafana.home.arpa   -> 192.168.1.238
dns01.home.arpa     -> 192.168.1.195
```

The service is currently being validated on selected clients before any network-wide DNS distribution through the router.

## Remote Administration

The previous Debian LXC `docker01` was administered remotely from Windows using SSH. It is currently offline after the 23 September 2026 cleanup and will be configured again when rebuilt.

The Ubuntu VM on PVE-02 can be administered from other LAN systems, including PVE-01:

```bash
ssh cesar@192.168.1.106
```

A normal Linux user was created instead of using `root` for daily administration.

Administrative commands can be executed using:

```bash
sudo
```

Example:

```bash
sudo whoami
```

Expected result:

```text
root
```

The Proxmox nodes can also be administered over SSH for infrastructure maintenance. During the 15 September networking session, PVE-01 was used to connect directly to PVE-02:

```bash
ssh root@192.168.1.165
```

## SSH Key Authentication

An Ed25519 SSH key pair was created on Windows.

```powershell
ssh-keygen -t ed25519 -C "cesar-homelab"
```

The private key remains on the Windows computer:

```text
C:\Users\cesar\.ssh\id_ed25519
```

The public key:

```text
C:\Users\cesar\.ssh\id_ed25519.pub
```

was added to the Debian server:

```text
/home/cesar/.ssh/authorized_keys
```

The Windows OpenSSH Authentication Agent (`ssh-agent`) was also enabled so the key can be unlocked once and reused for SSH sessions.

Useful commands:

```powershell
Get-Service ssh-agent
Start-Service ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519
ssh-add -l
ssh cesar@192.168.1.101
```

> The private SSH key, passwords and passphrases must never be stored in this repository.

## Commands Learned

### Linux / Proxmox

```bash
apt update
apt -s full-upgrade
apt full-upgrade
apt install
hostname -I
whoami
hostname
uptime
free -h
lscpu
groups
usermod
sudo
systemctl status
systemctl is-active
lsblk -f
lsblk -o NAME,SIZE,MODEL,TRAN
findmnt
smartctl
dmesg
pvesm status
pveversion
uname -r
qm status
qm config
qm reset
qm reboot
qm agent
qm guest cmd
cat /etc/pve/storage.cfg
cat /etc/network/interfaces
cat /etc/resolv.conf
ip -br addr
ip route
ip neigh
bridge link
ping -c 4
poweroff
reboot
sensors
dmidecode -t memory
dmidecode -t 16
ethtool nic0
timedatectl
systemctl --failed
journalctl -p 3 -b --no-pager
journalctl --disk-usage
df -h
df -i
pvecm status
pve-firewall status
systemctl list-timers --all
crontab -l
lspci
lsusb
diff -u
```

### Docker

```bash
docker ps
docker ps -a
docker images
docker version
docker logs
docker volume create
docker volume ls
docker restart
docker compose version
docker compose config
docker compose up -d
docker exec
docker kill --signal HUP
```

### Monitoring / networking

```bash
promtool check config
ethtool -S nic0
ip -s link show nic0
cat /proc/net/dev
tcpdump
```

### Ansible

```bash
ansible --version
ansible -i inventory.ini -m ping
ansible -i inventory.ini -m ansible.builtin.command -a "uptime"
ansible-playbook -i inventory.ini system-check.yml
ansible-playbook -i inventory.ini install-htop.yml -K
ansible-playbook -i inventory.ini system-audit.yml
ansible-playbook -i inventory.ini fix-hostnames.yml -K
ansible-playbook -i inventory.ini baseline.yml -K
ansible-playbook -i inventory.ini service-demo.yml -K
ansible-inventory -i inventory.ini --graph
ansible-playbook -i inventory.ini conditions-demo.yml
ansible-playbook -i inventory.ini conditions-facts.yml
ansible-playbook -i inventory.ini reboot-check.yml
ansible-playbook -i inventory.ini rolling-reboot.yml -K
ansible ubuntu-server -i inventory.ini -b -K -m ansible.builtin.reboot -a "reboot_timeout=300"
ansible-playbook -i inventory.ini maintenance.yml -K --check
ansible-playbook -i inventory.ini maintenance.yml -K
ansible ubuntu -i inventory.ini -m ansible.builtin.command -a "apt list --upgradable"
```

### SSH and Windows network diagnostics

```text
ssh
ssh -vvv
ssh-keygen
ssh-add
ping
arp -a
Test-NetConnection
curl.exe
```

## Learning Goals

The goal of this homelab is to develop practical skills in:

- Linux administration
- Networking
- Virtualization
- Docker and containers
- Docker Compose
- Monitoring
- Troubleshooting
- Cybersecurity
- Remote server administration
- Storage diagnostics
- Infrastructure documentation
- Infrastructure automation
- Configuration management with Ansible

## Current Progress

- [x] Installed Proxmox VE on the Lenovo V520s
- [x] Configured Proxmox no-subscription repository
- [x] Updated Proxmox
- [x] Upgraded Lenovo homelab node to 16 GB RAM
- [x] Upgraded Lenovo homelab node to 32 GB RAM (4 x 8 GB)
- [x] Confirmed Quadro P1000 PCIe detection and reserved it for future passthrough
- [x] Created Debian 13 LXC container
- [x] Configured networking with DHCP
- [x] Reserved a fixed DHCP address for docker01
- [x] Configured docker01 to start automatically
- [x] Installed Docker repository
- [x] Installed Docker Engine
- [x] Verified Docker service
- [x] Ran first Docker container (`hello-world`)
- [x] Learned Docker images, containers and logs
- [x] Created first persistent Docker volume
- [x] Installed and configured Portainer
- [x] Managed containers through Portainer
- [x] Learned Docker Compose basics
- [x] Learned YAML basics
- [x] Created first Portainer Stack
- [x] Deployed Uptime Kuma
- [x] Created persistent storage for Uptime Kuma
- [x] Monitored Proxmox VE with Uptime Kuma
- [x] Monitored Portainer with Uptime Kuma
- [x] Verified SSH server on docker01
- [x] Created a non-root Linux user
- [x] Configured sudo administrative access
- [x] Connected to docker01 using SSH from Windows
- [x] Created an Ed25519 SSH key pair
- [x] Configured SSH public-key authentication
- [x] Configured Windows ssh-agent
- [x] Added a second Proxmox node using a Dell OptiPlex 3090
- [x] Added a TP-Link 8-port Ethernet switch as the central wired homelab connection point
- [x] Verified static Proxmox management IP on PVE-02
- [x] Diagnosed network reachability versus application availability
- [x] Investigated EXT4 read-only recovery on PVE-02
- [x] Checked NVMe SMART health and Linux kernel storage logs
- [x] Recovered PVE-02 web management access
- [x] Documented the PVE-02 troubleshooting process
- [x] Tested Samsung SATA storage as the PVE-02 system disk
- [x] Used `lsblk` to verify the physical disk and Proxmox LVM layout
- [x] Investigated an undetected Kioxia NVMe device
- [x] Compared Linux storage detection with Dell BIOS/boot behaviour
- [x] Returned PVE-02 to stable headless operation on SATA storage
- [x] Verified ICMP connectivity in both directions between PVE-01 and PVE-02
- [x] Administered PVE-02 remotely from PVE-01 using SSH
- [x] Inspected `vmbr0`, `nic0`, routing and neighbour tables
- [x] Diagnosed and corrected the PVE-02 default gateway
- [x] Diagnosed and corrected PVE-02 DNS resolution
- [x] Configured the Proxmox no-subscription repository on PVE-02
- [x] Disabled unused Enterprise / Ceph Enterprise repositories on PVE-02
- [x] Practised safe upgrade simulation with `apt -s full-upgrade`
- [x] Updated PVE-01 and PVE-02 to Proxmox VE 9.2.20
- [x] Updated PVE-01 and PVE-02 to kernel `7.0.14-17-pve`
- [x] Updated PVE-02 to Proxmox VE 9.2.21 and kernel `7.0.14-20-pve`
- [x] Deployed the first workload on PVE-02
- [x] Created VM 100 `ubuntu-server` on PVE-02 and connected it through `vmbr0`
- [x] Installed Ubuntu Server 24.04.5 LTS on VM 100
- [x] Configured and tested SSH on the Ubuntu VM
- [x] Installed and tested QEMU Guest Agent
- [x] Reserved `192.168.1.106` for the Ubuntu VM using DHCP reservation
- [x] Configured VM 100 to start automatically with PVE-02
- [x] Reboot-tested VM 100 and verified IP, SSH and QEMU Guest Agent recovery
- [x] Added VM 101 `ubuntu-server-01` on PVE-02
- [x] Audited PVE-02 CPU, RAM, network and Samsung SSD 840 health
- [x] Installed Proxmox VE 9.2.21 on `pve3080b` at `192.168.1.167`
- [x] Exported Lenovo `backup-storage` to PVE-02 over NFS
- [x] Added `lenovo-backup` as Proxmox NFS storage on PVE-02
- [x] Validated VM 100 and VM 101 backups with `zstd -t`
- [x] Configured daily 03:00 automated backups for VM 100 and VM 101 with `keep-last=7`
- [x] Updated `pve3080` to Proxmox VE 9.2.21 and kernel `7.0.14-20-pve`
- [x] Completed a full baseline audit of `pve3080` before deploying workloads
- [x] Verified `pve3080` Ethernet at 1 Gb/s full duplex and validated gateway, Internet and DNS
- [x] Audited `pve3080` CPU, temperatures, RAM, swap, SSD SMART, LVM, filesystems and inodes
- [x] Verified `pve3080` hostname/FQDN, NTP and core Proxmox services
- [x] Removed the stale `nic1` network entry using backup, dependency search and diff verification
- [x] Completed a full baseline audit of `pve3080b`
- [x] Upgraded `pve3080b` to 16 GB DDR4 (2 x 8 GB at 2666 MT/s)
- [x] Revalidated Lenovo storage and NFS backup path after hardware upgrades
- [x] Created Debian 13 LXC 202 `ansible01` on `pve3080b`
- [x] Reserved `192.168.1.121` for `ansible01`
- [x] Installed and validated Ansible Core 2.19.11
- [x] Fixed the Debian locale configuration required by Ansible
- [x] Configured SSH key authentication from `ansible01` to VM 100
- [x] Created the first Ansible inventory
- [x] Verified the first Ansible `ping` against VM 100
- [x] Executed the first remote command through Ansible
- [x] Created and executed the first Ansible YAML playbook
- [x] Used `become` for a privileged package-management playbook
- [x] Demonstrated Ansible idempotence with the `htop` package state
- [x] Added VM 101 `ubuntu-server-01` as a second Ansible-managed host
- [x] Verified VM 101 SSH host fingerprint before trusting it
- [x] Configured SSH key authentication from `ansible01` to VM 101
- [x] Executed one Ansible playbook across both Ubuntu VMs
- [x] Created a system-audit playbook using Ansible Facts
- [x] Detected and corrected the `unbuntu-*` hostname typo on both VMs
- [x] Backed up `/etc/hostname` and `/etc/hosts` before changing hostnames
- [x] Validated hostname correction idempotence with `changed=0`
- [x] Created and applied a reusable Ubuntu package baseline
- [x] Moved common connection settings to `group_vars/ubuntu.yml`
- [x] Verified the inventory hierarchy with `ansible-inventory --graph`
- [x] Learned `notify` and handlers using the `cron` service
- [x] Verified handlers run only when a dependent configuration changes
- [x] Learned host-specific conditional execution with `when`
- [x] Used Ansible Facts in conditional logic
- [x] Used `stat` and `register` to detect `/var/run/reboot-required`
- [x] Identified pending kernel reboot requirements on both Ubuntu VMs
- [x] Checked active sessions before reboot maintenance
- [x] Rebooted VM 100 and VM 101 safely one at a time through Ansible
- [x] Verified both Ubuntu VMs on kernel `6.8.0-146-generic`
- [x] Confirmed no reboot remained pending after maintenance
- [x] Created `rolling-reboot.yml` with `serial: 1`
- [x] Verified rolling reboot logic skips hosts that do not require restart
- [x] Created a reusable `maintenance.yml` operational playbook
- [x] Tested maintenance safely with Ansible `--check`
- [x] Learned to use `check_mode: false` for verified read-only commands
- [x] Applied package upgrades sequentially to both Ubuntu VMs
- [x] Automatically rebooted hosts only when required during maintenance
- [x] Upgraded both Ubuntu VMs to kernel `6.8.0-147-generic`
- [x] Verified no reboot remained pending after maintenance
- [x] Verified no package upgrades remained pending after maintenance
- [x] Deployed the first infrastructure learning workload on `pve3080`
- [x] Created Debian 13 LXC 200 `monitor01`
- [x] Installed Docker and Docker Compose in `monitor01`
- [x] Deployed Uptime Kuma in `monitor01`
- [x] Installed Node Exporter on all four Proxmox hosts
- [x] Deployed Prometheus and configured all four Proxmox scrape targets
- [x] Deployed Grafana and connected the Prometheus data source
- [x] Built the `Homelab Piotto - Monitoring` dashboard
- [x] Added CPU, RAM, disk, load, download, upload and host-status panels
- [x] Investigated Linux NIC/bridge RX-drop counters without making unnecessary changes
- [x] Created Debian 13 LXC 201 `dns01`
- [x] Reserved `192.168.1.195` for `dns01`
- [x] Installed and configured BIND9
- [x] Created authoritative `home.arpa` forward zone
- [x] Created reverse DNS zone with PTR records
- [x] Validated BIND configuration with `named-checkzone` and `named-checkconf`
- [x] Verified internal and external DNS resolution with `dig`
- [x] Verified DNS resolution from Windows with `nslookup`
- [x] Accessed Grafana through `grafana.home.arpa`
- [x] Added `dns01` to Node Exporter, Prometheus and Grafana
- [x] Added Uptime Kuma Ping and DNS service monitors for `dns01`
- [ ] Decide on router-wide DNS rollout after client stability testing
- [ ] Configure Uptime Kuma notifications
- [ ] Create a homelab status page
- [ ] Learn Docker networking in more depth
- [ ] Improve homelab security
- [ ] Revisit NVMe support on PVE-02 using a safe test path
- [ ] Monitor PVE-02 storage health
