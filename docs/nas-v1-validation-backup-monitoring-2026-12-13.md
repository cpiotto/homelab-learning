# NAS V1 — operational validation, recovery and monitoring

**Date:** 13 December 2026  
**Status:** Core V1 implementation and acceptance tests complete within the defined scope. First scheduled family backup at 06:00 on 14 December remains to be observed. Not a fully redundant or disaster-proof storage service.

This case study continues the [12 December deployment](nas-raid1-family-storage-2026-12-12.md). Earlier phases cover [disk qualification](nas-hdd-validation-2026-12-06.md) and [Samba preparation](nas-samba-preparation-2026-12-06.md). The earlier observations remain historical evidence.

## Objective and architecture

Deliver authenticated local network storage, protect important files with mirroring and independent versioned backups, verify recovery, and integrate operational metrics into existing monitoring. Reuse the existing Proxmox and Lenovo hardware without purchasing additional equipment for V1.

```mermaid
flowchart TD
    C[LAN SMB clients] --> N[nas01 / Debian 13 / LXC 205]
    N --> F[Family and Personal / ext4 RAID 1]
    N --> S[Storage / independent ext4]
    N --> M[Media / independent ext4]
    F --> A[Disk A partition 1]
    F --> B[Disk B partition 1]
    S --> A2[Disk A partition 2]
    M --> B2[Disk B partition 2]
    F --> R[Daily rsync versioned backup]
    R --> L[Separate Lenovo host / NFS 4.2]
    N --> V[Proxmox vzdump rootfs backup]
    V --> L
    H[Host configuration archive] --> L
    A --> E[SMART Python collector / Node Exporter]
    B --> E
    F --> E
    R --> E
    E --> P[Prometheus / monitor01]
    P --> G[Grafana NAS dashboard]
```

The host is pve3080 (Dell OptiPlex 3080 Micro, i5-10500T, 16 GB RAM, internal SSD). Two 4 TB Seagate ST4000VX016 drives share a USB enclosure and power supply. The unprivileged container has 2 vCPU, 2 GB RAM and an 8 GB SSD root filesystem. Host UUID mounts and bind mounts separate application configuration from data.

| Volume | Nominal capacity | Protection | Useful filesystem capacity observed |
| --- | ---: | --- | ---: |
| Family and Personal | 2 TB | RAID 1 plus separate versioned backup, subject to capacity | 1,967,320,694,784 bytes |
| Storage | 2 TB | None | 1,968,166,604,800 bytes |
| Media | 2 TB | None | 1,968,166,604,800 bytes |
| Total | 6 TB | Mixed | 5,903,653,904,384 bytes |

## 1. Storage acceptance and startup protection

Both complete read-only surface scans had zero reported errors (6 h 57 min 32 s and 7 h 12 min 36 s). On 13 December, /proc/mdstat reported [2/2] [UU] with no resync running. mdadm --detail reported clean, two active and working members, no failed members or spares. Both drives returned SMART PASSED with zero reallocated, pending, offline uncorrectable, reported uncorrectable, command timeout and CRC raw counters. Post-sync temperatures were 30 and 29 degrees Celsius. USB SMART log visibility remains limited; neither disk has been subjected to a full destructive write test.

A controlled host reboot at approximately 19:12 GMT demonstrated automatic array assembly, three ext4 mounts, CT 205 startup and active Samba. Windows access and Family file create/read/delete were confirmed by the operator.

The missing-mount guard was tested after stopping CT 205: the Storage mount was stopped and temporarily masked at runtime. CT startup failed and the container remained stopped. After unmasking and remounting Storage, CT 205 started and Samba returned active. This validates a software-controlled missing-mount scenario, not physical disk failure. The design intentionally blocks the entire container if any required volume is missing, even when the mirrored Family volume is available.

Read-only checks:
```bash
cat /proc/mdstat
mdadm --detail /dev/md0
df -B1 /srv/nas/{family,storage,media}
pct status 205
pct exec 205 -- systemctl is-active smbd
```

## 2. Samba access and isolation

Four individually authenticated accounts share a family group. Family is group-writable; Personal maps each login to its own 0700 directory using Samba %u; Media is read-only for non-admin users; Storage is administrator-only. No guest access, SMB1 disabled, LAN IPv4 allowlist, and unprivileged UID/GID mapping. The temporary SSD-backed Shared export was removed after checking its contents, preserving a configuration backup. Final SMB enumeration returned Family, Personal, Media, Storage and IPC$.

All four users demonstrated local private-directory access. The two remaining non-admin accounts created separate test directories via SMB and each saw only its own directory; cross-user lookup returned NT_STATUS_OBJECT_NAME_NOT_FOUND. Earlier tests verified non-admin Family write access, Storage denial and Media write denial. The operator also validated Windows access after reboot. The full final permission matrix (including every user's Media file-content read and admin write on every final share) was not exhaustively retested. Personal directories are access-controlled, not encrypted or private from privileged administrators. Earlier SMB3.1.1 signing was observed; encryption was not negotiated. External/IPv6 access and final encryption policy were not independently verified.

## 3. Three independent backup layers

### Container configuration and root filesystem

The existing Proxmox 04:00 stop-mode ZSTD job on lenovo-backup was extended to CT 205, with keep-last=7. A manual vzdump completed on 13 December in approximately 13 seconds, creating an approximately 244 MiB archive (833 MiB raw). The original CT restarted successfully.

The archive explicitly excluded mp0, mp1 and mp2: bind-mounted family, storage and media data require separate protection.

A recovery exercise restored the archive as a temporary CT 100 with its own 8 GiB root disk. Before starting it, network configuration was removed and bind mounts were verified absent; onboot was disabled. The isolated clone started, Samba became active, all four Samba accounts and four share definitions were present, and an administrator authenticated successfully via loopback with the original password. The clone was then shut down and destroyed. This verifies application configuration and authentication recovery, not recovery of mounted data.

### Family data

A separate NFS 4.2 destination on the Lenovo host was reused. Initial rsync copy preserved numeric UID/GID and mode 0600. A sample 29-byte file was restored to an isolated host directory; SHA-256, ownership and permissions matched. Hard-link support on NFS was confirmed.

The root-owned /usr/local/sbin/nas-family-backup.sh implements:
- source mount and filesystem UUID verification; destination NFS type and expected export verification;
- exclusive flock; conservative free-space check retaining 50 GiB plus a 1 GiB margin and estimated source size;
- rsync -aH --numeric-ids with --link-dest to reuse unchanged files, writing to a temporary directory;
- publication by rename after successful copy and mount recheck;
- retention of the latest seven successfully published timestamped snapshots.

A first manual baseline named current remains outside snapshot retention. Tests showed identical inodes for unchanged sample files; after changing the file from 29 to 39 bytes, the earlier snapshot hashes remained unchanged and the new snapshot had a different hash and inode. Some observed modification times changed unexpectedly; full metadata immutability is not claimed. Additional runs verified the oldest snapshot was removed at the seven-snapshot retention boundary. Failed/incomplete directories may require manual cleanup. Live rsync is not a point-in-time filesystem snapshot.

A systemd oneshot service and persistent daily timer schedule the backup at 06:00 local time. Manual service runs succeeded, including the monitoring-integrated run at 21:31:31 GMT. First scheduled execution remains pending for 14 December; seven snapshots means seven successful runs, not necessarily seven calendar days.

The Lenovo NFS filesystem had approximately 128 GiB free during planning; the conservative reserve and shared Proxmox backup usage substantially limit the protected data volume. The entire 2 TB Family volume cannot currently be backed up at full capacity. Storage and Media are not backed up by this workflow.

### Host configuration

A root-only compressed archive on the Lenovo NFS share was updated at 21:41 on 13 December (4.1 KiB, mode 0600). gzip -t succeeded and tar -tzf confirmed all fourteen intended files:
- /etc/fstab, /etc/mdadm/mdadm.conf, /etc/pve/lxc/205.conf and /etc/pve/jobs.cfg;
- mount protection drop-in for CT 205;
- family backup service, timer and monitoring override;
- SMART service and timer, Node Exporter defaults;
- family backup shell script, SMART Python script and backup metric shell script.

Earlier archive retained. Archive integrity and inventory are verified; complete bare-metal host restoration has not been tested. Restore requires recreating relevant directories and enabling services/timers appropriately. Grafana dashboard JSON is separate from this host archive.

## 4. Monitoring implementation

Existing Node Exporter on pve3080 already exposes mdadm metrics (active/required/failed member counts, sync progress). Enabled its textfile collector at /var/lib/prometheus/node-exporter using /etc/default/prometheus-node-exporter; collector success was 1 and scrape error 0.

The Python standard-library script nas-smart-metrics.py queries each whole disk by persistent by-id path using smartctl -j -H -A -d sat. It parses structured temperature and hours fields rather than packed raw Seagate temperature values. It extracts critical ATA attributes 5, 187, 188, 197, 198 and 199, distinguishes SMART health from collection failure, limits subprocess execution to 30 seconds per disk and atomically replaces the .prom file. Collection failures publish success=0 rather than reporting a false healthy reading. The service runs as root to access SMART, with a 90-second startup timeout, and its timer triggers every five minutes. Disk serials are omitted from public examples.

| Metric family | Meaning |
| --- | --- |
| nas_smart_health | 1 passed, 0 failed |
| nas_smart_temperature_celsius | Current disk temperature |
| nas_smart_power_on_hours | Drive operating hours |
| nas_smart_reallocated_sectors / pending_sectors / uncorrectable_sectors | Sector health indicators |
| nas_smart_reported_uncorrectable / command_timeouts / crc_errors | Other critical raw ATA attributes |
| nas_smart_collection_success | Per-disk collection result |
| nas_smart_collection_timestamp_seconds | Timestamp of successful sample |
| nas_family_backup_last_success_timestamp_seconds | Completion time of last successfully monitored family backup |

The backup service uses ExecStartPost to atomically publish a completion timestamp only after successful backup execution. A metric-write failure would also make the overall systemd service fail; this should be investigated separately from data-copy failure. An old timestamp indicates a potentially overdue backup, not its specific cause or continued presence of the backup media.

Validation: 22 SMART series exposed by Node Exporter; the first automatic SMART collection at 21:25:16 completed successfully. Prometheus returned both temperatures at 30 degrees Celsius with instance=pve3080 and job=node_exporter. The backup service completed at 21:31:31 and the Prometheus backup age query returned approximately 0.025806 hours (93 seconds).

Representative PromQL:
```promql
node_md_disks{instance="pve3080",device="md0",state="active"}
nas_smart_temperature_celsius{instance="pve3080"}
nas_smart_collection_success{instance="pve3080"}
(time() - nas_smart_collection_timestamp_seconds{instance="pve3080"}) / 60
(time() - nas_family_backup_last_success_timestamp_seconds{instance="pve3080"}) / 3600
100 * (1 - node_filesystem_avail_bytes{instance="pve3080",mountpoint=~"/srv/nas/(family|storage|media)"} / node_filesystem_size_bytes{instance="pve3080",mountpoint=~"/srv/nas/(family|storage|media)"})
```

Imported the English-language **NAS — Storage, Health & Backup** Grafana dashboard (UID homelab-nas-v1) with eleven panels for RAID, SMART, temperatures, hours, critical errors, three filesystem utilisation gauges, backup age, collection status and age. Operator screenshot confirmed populated panels. Filesystem utilisation near zero was consistent with df showing about 2.1 MB used per volume; df rounds its positive percentage up. Operational thresholds include temperature 45/50 degrees Celsius, utilisation 75/90%, backup age 26/48 hours and SMART age 10/15 minutes. These are chosen dashboard thresholds, not manufacturer specifications or configured notifications. No automatic alert delivery or failure-injection test of the SMART collector was performed. Missing/stale metrics must not be interpreted as healthy.

## 5. Acceptance and remaining risk

| Test | Result |
| --- | --- |
| Independent read-only surface scans | Pass |
| RAID initial synchronisation and post-sync SMART | Pass |
| Host restart and automatic mounts/service | Pass |
| Missing Storage mount blocks CT startup; recovery after remount | Pass |
| Representative positive and negative Samba access tests | Pass |
| Temporary SSD share removal | Pass |
| Container backup and isolated restore/authentication | Pass |
| Family sample restore with hash and permissions | Pass |
| Version retention and sample content preservation | Pass |
| Automatic SMART collection and Prometheus ingestion | Pass |
| Backup completion metric and dashboard display | Pass |
| Updated host configuration archive integrity and contents | Pass |
| First daily scheduled family backup | Pending observation |
| Disk removal/failure, rebuild and full host disaster recovery | Not tested |

Core V1 is accepted for its limited operational scope. RAID is not backup. Independent volumes have no redundancy; the USB bridge, enclosure and power supply are shared failure domains. Online NFS copies are not immutable or off-site. The backup capacity must be increased before storing substantial irreplaceable data, and a separate offline/off-site copy is recommended. No exhaustive permission audit, destructive write verification, long-term performance benchmark or physical failover/rebuild is claimed. No expansion is required to close this learning stage; future work is recorded rather than started.

## Skills demonstrated

Linux storage and troubleshooting, mdadm and ext4, systemd dependencies and timers, Proxmox LXC and recovery, Samba least privilege, NFS and rsync, ownership preservation, hash-based recovery verification, Python JSON parsing, atomic metrics publication, Prometheus/PromQL, Grafana and operational documentation. The project demonstrates practical junior IT infrastructure and support skills through observable positive and negative tests rather than installation alone.
