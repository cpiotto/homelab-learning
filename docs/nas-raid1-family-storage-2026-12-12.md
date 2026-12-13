# NAS deployment — hybrid RAID 1 storage and authenticated family shares

**Date:** 12 December 2026  
**Status:** Operational implementation; initial RAID synchronisation and final acceptance tests outstanding.

**Follow-up (13 December):** This document preserves the deployment-day state. See [NAS V1 operational validation, recovery and monitoring](nas-v1-validation-backup-monitoring-2026-12-13.md) for completed tests, remaining limitations and current status.

## Objective

Deploy permanent network storage using existing Proxmox infrastructure and two independently validated 4 TB drives. Protect important family data with mirroring while retaining additional capacity for replaceable data. Apply least-privilege SMB access and document evidence rather than treating installation as completion.

Previous phases: [HDD diagnostics](nas-hdd-validation-2026-12-06.md) and [Samba service preparation](nas-samba-preparation-2026-12-06.md).

## Architecture

```mermaid
flowchart TD
    C[Authenticated LAN clients] --> S[nas01: Debian 13 unprivileged LXC 205 / Samba]
    S --> F[Family and Personal]
    S --> G[Storage]
    S --> M[Media]
    F --> R[Host md0 RAID 1 / ext4 / 2 TB]
    R --> A1[Disk A partition 1 / 2 TB]
    R --> B1[Disk B partition 1 / 2 TB]
    G --> A2[Disk A partition 2 / ext4 / 2 TB]
    M --> B2[Disk B partition 2 / ext4 / 2 TB]
```

- Host: Dell OptiPlex 3080 Micro, Intel Core i5-10500T, 16 GB RAM; internal 256 GB SSD for Proxmox and LXC root filesystems.
- CT 205: 2 vCPU, 2 GB RAM, 512 MB swap, 8 GB SSD rootfs, unprivileged Debian 13, start on boot. Existing DHCP reservation: 192.168.1.211.
- Dual-bay JMicron USB enclosure, UAS at 5 Gbit/s; both disks share a USB connection and enclosure power.
- Two Seagate SkyHawk ST4000VX016 4 TB disks, purchased for £90 each (excluding any delivery costs).
- Approximately 6 TB nominal usable capacity before filesystem overhead (2 TB mirrored plus two independent 2 TB volumes); about 1.8 TiB per mounted volume as displayed by df. The two independent volumes are not a striped array and have no redundancy.

## 1. Disk qualification

The incorrect ST4000VX007 supplied earlier was returned and replaced with the requested ST4000VX016. Both correct disks were separately subjected to full read-only surface scans before partitioning.

| Evidence | Disk A (replacement) | Disk B (original) |
| --- | ---: | ---: |
| Model | ST4000VX016 | ST4000VX016 |
| Capacity (bytes) | 4,000,787,030,016 | 4,000,787,030,016 |
| Power-on hours before / after test | 31,259 / 31,280 | 10,779 / 10,800 |
| Read-only scan duration | 7 h 12 min 36 s | 6 h 57 min 32 s |
| Approx. average throughput | 154.1 MB/s | 159.7 MB/s |
| Bad blocks / reported errors | 0 / 0 | 0 / 0 |
| Critical SMART sector counters | Zero before and after | Zero before and after |

The scans used badblocks -b 4096 -sv via transient systemd services, avoiding dependence on the browser terminal. The replacement scan started on 11 December and finished on 12 December. SMART PASSED was attribute-based; the USB bridge did not expose the complete SMART error or self-test logs. No destructive write surface scan was performed. The replacement had substantially more operating hours; neither successful scan guarantees future reliability.

## 2. Host storage implementation

Disk identities were checked using persistent /dev/disk/by-id paths before destructive operations. Serial numbers and filesystem UUIDs are omitted here; use local inventory to identify devices. GPT was created on each disk, with partition 1 from 1 MiB to 1907349 MiB (RAID flag enabled) and partition 2 from that boundary to the end. Each first partition is 1,999,999,336,448 bytes; each second partition is 2,000,785,768,448 bytes.

The following is a historical configuration reference, **not a command sequence to rerun on populated disks**. Variables A1 and B1 denote the verified persistent first-partition paths; A2 and B2 denote the respective second-partition paths.

```bash
mdadm --create /dev/md0 --name=family --level=1 --raid-devices=2 --metadata=1.2 --bitmap=internal "$A1" "$B1"
mkfs.ext4 -L Family -m 0 /dev/md0
mkfs.ext4 -L Storage -m 0 "$A2"
mkfs.ext4 -L Media -m 0 "$B2"
```

The mdadm configuration was backed up, the array definition recorded using mdadm --detail --scan and initramfs updated. The update reported that no proxmox-boot-uuids file was found, skipping ESP synchronisation; boot recovery still requires testing.

The host mounts filesystems by UUID, not by changing /dev/sdX names. /etc/fstab was backed up before the following entries were added (placeholders stand for actual UUIDs):

```fstab
UUID=<family-uuid>  /srv/nas/family  ext4  defaults,nofail,x-systemd.device-timeout=30s  0 2
UUID=<storage-uuid> /srv/nas/storage ext4  defaults,nofail,x-systemd.device-timeout=30s  0 2
UUID=<media-uuid>   /srv/nas/media   ext4  defaults,nofail,x-systemd.device-timeout=30s  0 2
```

findmnt --verify --verbose reported zero errors; systemctl daemon-reload addressed stale systemd mount configuration. All three volumes mounted and reported approximately 1.8 TiB each. Data subdirectories were created only after mountpoint checks.

## 3. LXC integration and startup protection

The unprivileged container uses UID/GID mapping 0 -> 100000 for 65536 IDs. Container UID/GID 1000 maps to host 101000; the data directories were initially assigned that host ownership with mode 0770. The container was shut down before adding bind mounts:

```bash
pct set 205 -mp0 /srv/nas/family/data,mp=/srv/nas/family \
  -mp1 /srv/nas/storage/data,mp=/srv/nas/storage \
  -mp2 /srv/nas/media/data,mp=/srv/nas/media
```

A systemd drop-in at /etc/systemd/system/pve-container@205.service.d/nas-mounts.conf prevents normal service startup against absent mounts:

```ini
[Unit]
RequiresMountsFor=/srv/nas/family /srv/nas/storage /srv/nas/media
[Service]
ExecStartPre=/usr/bin/mountpoint -q /srv/nas/family
ExecStartPre=/usr/bin/mountpoint -q /srv/nas/storage
ExecStartPre=/usr/bin/mountpoint -q /srv/nas/media
```

The drop-in was confirmed with systemctl cat and CT startup succeeded. df -hT inside the CT confirmed the expected filesystems. The normal start path is verified; the missing-mount negative test is not. The intentional fail-closed design can prevent the entire CT from starting if any independent volume is unavailable, even if the mirrored Family data survives. This is an availability trade-off, not evidence of lost data. Nesting remains disabled because the service works without it.

## 4. Access control

Four Linux and Samba accounts were provisioned with separate passwords and membership in nasfamily (GID 1001). Family members' names are replaced with role labels in this public case study. Additional users have nologin shells. Passwords are not recorded.

| Share | Administrator | Other family accounts | Storage |
| --- | --- | --- | --- |
| Family | Read/write | Read/write | RAID 1 |
| Personal | Own directory only via SMB | Own directory only via SMB | RAID 1 |
| Media | Read/write | Read-only | Independent disk B |
| Storage | Read/write | Denied | Independent disk A |
| Shared (temporary) | Read/write | Denied by configuration | SSD |

| Container path | Ownership | Mode |
| --- | --- | --- |
| /srv/nas/family | root:nasfamily | 0750 |
| /srv/nas/family/shared | admin:nasfamily | 2770 |
| /srv/nas/family/personal | root:nasfamily | 0710 |
| /srv/nas/family/personal/USERNAME | respective user/private group | 0700 |
| /srv/nas/media | admin:nasfamily | 2750 |
| /srv/nas/storage | admin:admin | 0770 |

The setgid bit on shared directories supports inherited group ownership. Personal directories rely on filesystem permissions and Samba's per-user %u path; they are not encrypted, and privileged administrators can access them.

The existing global Samba configuration was retained: standalone server, user authentication, no guest mapping, minimum SMB2_02, loopback and eth0 binding, IPv4 LAN and loopback allowlist, printer services disabled. External and IPv6 access restrictions have not been independently tested. The relevant share configuration is reproduced with the administrator login replaced by ADMIN (substitute the actual local login before use):

```ini
[Family]
   path = /srv/nas/family/shared
   browseable = yes
   read only = no
   guest ok = no
   valid users = @nasfamily
   force group = nasfamily
   create mask = 0660
   force create mode = 0660
   directory mask = 0770
   force directory mode = 2770

[Personal]
   path = /srv/nas/family/personal/%u
   browseable = yes
   read only = no
   guest ok = no
   valid users = @nasfamily
   create mask = 0600
   directory mask = 0700
   follow symlinks = no

[Media]
   path = /srv/nas/media
   browseable = yes
   read only = yes
   guest ok = no
   valid users = @nasfamily
   write list = ADMIN
   create mask = 0640
   force create mode = 0640
   directory mask = 0750
   force directory mode = 2750

[Storage]
   path = /srv/nas/storage
   browseable = yes
   read only = no
   guest ok = no
   valid users = ADMIN
   create mask = 0660
   directory mask = 0770
```

The temporary Shared share remains configured for the administrator. The old configuration was saved as /etc/samba/smb.conf.bak-family. The replacement was validated with testparm before activation; smbd was restarted and reported active. The existing GnuTLS compatibility warning was noted; it does not establish that a connection used weak cryptography.

## 5. Validation evidence

| Test | Result |
| --- | --- |
| Independent read-only full-disk scans | Pass, both disks |
| Stable critical SMART counters after scans | Pass |
| Three ext4 mounts and container bind mounts | Pass |
| Administrator local file creation/read/deletion on three volumes | Pass |
| Windows administrator create/edit/delete on initial HDD-backed shares and temporary Shared | Operator confirmed, before final ACL revision |
| Four Samba accounts present | Confirmed |
| Four private directories: local create/read/delete as respective users | Pass |
| Selected cross-user local directory access attempts | Denied as expected |
| Final Samba configuration syntax and service restart | Pass |
| One non-admin family account: SMB authentication and share listing | Pass |
| Same account: Storage tree connection | NT_STATUS_ACCESS_DENIED |
| Same account: Personal directory listing | Pass |
| Same account: Family mkdir/list/rmdir | Pass |
| Same account: Media directory listing | Pass |
| Same account: Media mkdir | NT_STATUS_ACCESS_DENIED |
| Remaining two family accounts over SMB, per-user mapping/isolation | Pending |
| Actual file-content read on Media under final family ACL | Pending |
| Host reboot, missing-mount protection and recovery | Pending |

Example read-only verification and controlled test commands (run on host, substitute actual account at USERNAME; password entered interactively):

```bash
pct exec 205 -- systemctl is-active smbd
pct exec 205 -- smbclient -L //127.0.0.1 -U USERNAME
pct exec 205 -- smbclient //127.0.0.1/Storage -U USERNAME -c 'ls'
pct exec 205 -- smbclient //127.0.0.1/Personal -U USERNAME -c 'ls'
pct exec 205 -- smbclient //127.0.0.1/Family -U USERNAME -c 'mkdir Test-ACL; ls; rmdir Test-ACL'
pct exec 205 -- smbclient //127.0.0.1/Media -U USERNAME -c 'ls'
pct exec 205 -- smbclient //127.0.0.1/Media -U USERNAME -c 'mkdir Test-ACL'
```

Use an unused test directory name. The last command should be denied for a non-admin account; if it unexpectedly succeeds, investigate and remove the empty test directory. Share enumeration is not proof of authorisation: Storage remains visible but its tree connection was denied. A successful loopback test is not a substitute for testing final permissions from remote clients.

## 6. RAID synchronisation and thermal behaviour

Latest observed output on 12 December:

```text
md0 : active raid1 sdc1[1] sdb1[0]
      1952992256 blocks super 1.2 [2/2] [UU]
      [===========>.........]  resync = 57.7% (1127289088/1952992256) finish=116.8min speed=117744K/sec
      bitmap: 9/15 pages [36KB], 65536KB chunk
```

Both members were active, but initial synchronisation was incomplete. The speed was approximately 120.6 MB/s (decimal), and remaining time was an estimate, not a completion guarantee. An earlier observation was 13.5%.

| Observation | Disk A | Disk B |
| --- | ---: | ---: |
| During single-disk scan with both installed, before fan | 43 °C | 41 °C |
| During RAID sync, fan off | 41 °C | 40 °C |
| During RAID sync, fan on (20:41) | 36 °C | 36 °C |
| Latest during RAID sync, fan in use | 34 °C | 34 °C |

The observed reduction during RAID synchronisation was 7 °C and 6 °C relative to the earlier fan-off measurement. Existing external extraction fan was reused. This is observational evidence, not a controlled thermal benchmark; ambient temperature and workload were not held constant.

```bash
cat /proc/mdstat
mdadm --detail /dev/md0
for disk in sdb sdc; do
  echo "=== $disk ==="
  smartctl -A -d sat /dev/$disk | grep Temperature_Celsius
done
```

The sdX names were correct at the time of testing; re-identify after reboot. Avoid unplugging the enclosure or intentionally interrupting synchronisation.

## 7. Limitations and closure criteria

- [x] Validate both replacement/original drives independently.
- [x] Implement hybrid mirror plus independent storage and persistent mount configuration.
- [x] Integrate unprivileged container, configure startup mount protection and authenticated shares.
- [x] Validate administrator initial access and selected family account positive/negative SMB tests.
- [ ] Confirm completed RAID resync, clean array status and post-sync SMART attributes.
- [ ] Complete remaining SMB account and private-path isolation tests; verify final administrator permissions.
- [ ] Inspect temporary SSD-backed Shared contents and retire share safely.
- [ ] Test controlled host reboot, mount order, service recovery and missing-mount behaviour after sync.
- [ ] Establish an independent backup and perform a sample restore before relying on NAS as sole storage.
- [ ] Integrate basic disk temperature/RAID health monitoring with existing Prometheus/Grafana as a follow-up; no new hardware required.

RAID 1 is not a backup: accidental deletion, ransomware, enclosure or power failure and other shared faults can affect both copies. The two independent volumes lose their respective data if their disk fails. Proxmox container backups do not include host bind-mounted data; arrange separate backups. No disk-failure simulation, rebuild validation, full write-integrity test or performance benchmark has been completed. The NAS is operational for testing, not yet accepted as the sole location for important data.

## Skills demonstrated

Linux storage administration, GPT, mdadm RAID 1, ext4, persistent UUID mounts, systemd dependencies, LXC UID/GID mapping, Samba authentication, discretionary access control, positive and negative testing, SMART diagnostics, thermal monitoring, capacity planning, risk assessment and evidence-based documentation. These are transferable to IT support and junior infrastructure roles.
