# NAS storage validation — Seagate SkyHawk 4 TB

**Date:** 4–6 December 2026  
**Status:** One drive accepted for the next deployment stage; NAS deployment pending.

## Objective

Validate second-hand storage before creating a redundant NAS, using existing Proxmox hardware and non-destructive diagnostics. Establish reproducible acceptance criteria and investigate USB connectivity and long-running Linux processes.

## Environment

| Component | Configuration |
| --- | --- |
| Host | Dell OptiPlex 3080 Micro, `pve3080` |
| CPU / RAM | Intel Core i5-10500T / 16 GB |
| Kernel | 7.0.14-20-pve |
| System drive | Samsung 256 GB SATA SSD, `/dev/sda` |
| External storage | Dual-bay USB enclosure, JMicron JMS56x (152d:9561) |
| Validated drive | Seagate ST4000VX016-3CV104, 4,000,787,030,016 bytes |
| Tools | lsusb, lsblk, smartctl 7.5, badblocks, systemd, journalctl |

```text
pve3080 (Proxmox host)
├── SATA SSD: OS / LVM / existing containers
└── USB 3.x (5 Gbit/s, UAS)
    └── JMicron dual-bay enclosure
        ├── 4 TB ST4000VX016: read validation completed
        └── Second bay: replacement drive pending
```

## 1. Identify hardware and diagnose link speed

Initially the enclosure was detected on `pve3080b` at USB 2.0 speed. The host was identified physically using `lsusb`. Moving the enclosure to a SuperSpeed port on the intended NAS host, `pve3080`, resolved the speed limitation without changing the original cable.

```bash
lsusb
lsusb -t
lsblk -o NAME,SIZE,MODEL,SERIAL,TRAN,FSTYPE,MOUNTPOINT
```

Observed USB topology before and after:

```text
Before: Class=Mass Storage, Driver=uas, 480M
After:  Class=Mass Storage, Driver=uas, 5000M
```

This is a 10.4-fold improvement in negotiated interface bandwidth, not a measured tenfold disk throughput improvement. UAS (USB Attached SCSI) was active in both observations.

The external drive appeared as `/dev/sdb`, separate from the Proxmox system SSD. Existing partitions were detected; no formatting or RAID creation was performed. Device names can change after reconnection: always verify model, serial and mount status before running diagnostics. Serial numbers are omitted from this public case study.

## 2. Verify inventory and initial SMART health

The order specified two ST4000VX016 drives. One delivered drive was a ST4000VX007, confirmed by both Linux identification and its physical label. It reported 32,893 power-on hours and zero reallocated, pending and offline uncorrectable sectors. Testing was stopped and a supplier replacement requested because the item did not match the order. The other drive matched the requested model and reported 10,779 power-on hours.

```bash
smartctl -a -d sat /dev/sdb
```

The enclosure exposed SMART attributes but did not provide all ATA output registers or SMART error/self-test logs. The reported health result was therefore based on attribute checks only:

```text
SMART overall-health self-assessment test result: PASSED
Warning: This result is based on an Attribute check.
Read SMART Error Log failed: scsi error aborted command
Read SMART Self-test Log failed: scsi error aborted command
```

Trying `-d sat,12` on the initially delivered VX007 did not resolve the limitation. A short self-test result could not be independently confirmed from its log. This is a known limitation of the observed USB/ATA command path, not proof of disk failure.

## 3. Troubleshoot long-running diagnostic execution

A read-only surface scan was selected because the operating system could read the entire block device directly, independently of SMART self-test log access.

```bash
badblocks -b 4096 -sv /dev/sdb
```

The foreground scan stopped or lost its visible result after the client session was disconnected. No running process was found afterwards. A second attempt used:

```bash
nohup badblocks -b 4096 -sv /dev/sdb > /root/hdd-test.log 2>&1 &
```

That attempt explicitly reported interruption at block 253734208, approximately 25.98% complete, with zero errors up to that point. A filtered kernel journal query returned no matching entries:

```bash
pgrep -a badblocks
journalctl -k --since "today" | grep -Ei 'usb|uas|sdb|reset|disconnect|I/O error' | tail -n 60
```

The cause of the interruptions was not established. A lack of matching kernel messages does not rule out hardware or connection problems. An initial transient unit named `hdd-test` could not be found and had no journal entries. A new unit named `hdd-scan` started successfully on the VX007; it was subsequently stopped for the supplier return.

For the correct VX016, the successful approach was a transient system service:

```bash
systemd-run --unit=hdd016-scan "$(command -v badblocks)" -b 4096 -sv /dev/sdb
systemctl is-active hdd016-scan
```

Here `-b 4096` sets the test block size, `-s` reports progress and `-v` enables verbose output. Without `-w` or `-n`, the scan is read-only. Do not add destructive write-test options to an occupied disk.

The service runs independently of the browser terminal, provided the host and enclosure remain powered. It is not configured to resume automatically after a host reboot.

## 4. Monitor and validate completion

```bash
journalctl -u hdd016-scan -n 10 --no-pager
journalctl -u hdd016-scan -a -o cat --no-pager | tr '\r' '\n' | tail -n 10
```

The journal initially displayed progress as `[48K blob data]` because the program used carriage returns for in-place updates. Showing all entries in raw message format and translating carriage returns to newlines made progress readable.

Recorded evidence:

```text
Dec 05 18:15:07 ... Checking blocks 0 to 976754645
92.28% done, 6:07:18 elapsed. (0/0/0 errors)
95.23% done, 6:25:32 elapsed. (0/0/0 errors)
99.34% done, 6:52:53 elapsed. (0/0/0 errors)
done00% done, 6:57:32 elapsed. (0/0/0 errors)
Pass completed, 0 bad blocks found. (0/0/0 errors)
hdd016-scan.service: Deactivated successfully.
```

| Metric | Result |
| --- | --- |
| Start | 5 December 2026, 18:15:07 GMT |
| Elapsed | 6 h 57 min 32 s |
| Blocks | 976,754,646 × 4,096 bytes |
| Approximate average throughput | 159.7 MB/s (decimal) |
| Bad blocks / reported errors | 0 / 0 |
| Service termination | Successful |

The scan covered the entire addressable block range. It completed early on 6 December. The progress slowed towards the end, consistent with normal mechanical disk behaviour, although physical platter position was not measured.

## 5. Post-test SMART comparison

The same drive was checked again on 6 December at 15:27 GMT.

| Attribute | Before | After |
| --- | ---: | ---: |
| 5 Reallocated_Sector_Ct | 0 | 0 |
| 9 Power_On_Hours | 10,779 | 10,800 |
| 12 Power_Cycle_Count | 7 | 7 |
| 183 Runtime_Bad_Block | 0 | 0 |
| 184 End-to-End_Error | 0 | 0 |
| 187 Reported_Uncorrect | 0 | 0 |
| 188 Command_Timeout | 0 | 0 |
| 193 Load_Cycle_Count | 5,471 | 5,527 |
| 194 Temperature_Celsius | 27 °C | 30 °C |
| 197 Current_Pending_Sector | 0 | 0 |
| 198 Offline_Uncorrectable | 0 | 0 |
| 199 UDMA_CRC_Error_Count | 0 | 0 |
| 241 Total_LBAs_Written | 48,716,034,337 | 48,716,034,337 |
| 242 Total_LBAs_Read | 446,255,067 | 8,260,292,235 |

The reported read counter increased by 7,814,037,168 LBAs, approximately 4.00 TB assuming 512-byte accounting units. The write counter was unchanged. This corroborates the read-only scan. The drive was not in the smartctl model database, so vendor-specific raw counters should be interpreted cautiously. The normalised read/seek error attributes remained above their thresholds; large raw Seagate error counters are not straightforward counts of failed operations.

The reported temperature range reached a maximum of 38 °C in the final snapshot. This is acceptable for the observed single-drive test; dual-drive thermal behaviour remains unverified.

## 6. Acceptance and limitations

- [x] Correct model and physical/electronic identity verified.
- [x] SuperSpeed USB connection and UAS observed.
- [x] Initial critical SMART attributes checked.
- [x] Full read-only surface scan completed with no reported bad blocks.
- [x] Post-test critical SMART attributes remained stable.
- [x] Browser-independent execution and journal retrieval demonstrated.
- [ ] Complete SMART error and self-test history accessible (USB limitation).
- [ ] Full write integrity, simultaneous dual-drive operation and recovery tested.

**Decision:** accept the ST4000VX016 for the next NAS deployment stage. This is not a guarantee of future reliability or a completed NAS deployment. No destructive write test was performed. The replacement disk must independently pass equivalent checks.

## 7. Next steps and closure

The read-validation stage for the correct disk is complete. A supplier replacement for the mismatched disk is pending. Do not create the storage pool until the replacement has been identified and validated, and the enclosure exposes both drives independently. Check stable device identifiers, capacity, simultaneous temperatures and connectivity. Evaluate the intended mirror implementation, then validate file sharing, monitoring, failure/recovery behaviour and independent backups. A two-drive mirror provides redundancy against one disk failure, not a substitute for backup.

## Skills demonstrated

Linux block-device identification, USB negotiation, SMART interpretation, safe non-destructive storage diagnostics, process/session management, transient systemd services, journal inspection and text processing, evidence-based troubleshooting, hardware inventory verification and documented acceptance criteria. These are transferable to entry-level IT support and infrastructure administration.
