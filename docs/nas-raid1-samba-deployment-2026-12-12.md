# NAS deployment — Linux RAID 1, LXC storage and authenticated Samba

**Date:** 11–12 December 2026  
**Status:** Operational deployment and initial access validation; RAID initial synchronisation and acceptance tests still in progress.

## Objective

Build a family NAS using the existing Proxmox host and two second-hand 4 TB HDDs. Prioritise redundancy for important personal and shared files while retaining inexpensive non-redundant capacity for other data. Separate storage management from file-serving duties and demonstrate Linux storage administration, least-privilege access, troubleshooting and evidence-based validation.

Previous stages: [HDD validation](nas-hdd-validation-2026-12-06.md) and [Samba service preparation](nas-samba-preparation-2026-12-06.md).

## 1. Hardware and architecture

| Component | Configuration |
| --- | --- |
| Host | Dell OptiPlex 3080 Micro, pve3080; i5-10500T, 16 GB RAM |
| Host OS | Proxmox VE 9.2.21, kernel 7.0.14-20-pve |
| System disk | Existing 256 GB SATA SSD; OS and LVM container root filesystems |
| HDDs | 2 × Seagate SkyHawk ST4000VX016-3CV104, 4 TB each, £90 per drive |
| Enclosure | JMicron JMS56x dual-bay USB enclosure, UAS, shared 5 Gbit/s connection |
| Service | nas01, Debian 13, unprivileged LXC 205; 2 vCPU, 2 GiB RAM, 512 MiB swap, 8 GiB SSD rootfs |
| Network | Private LAN, DHCP reservation 192.168.1.211, SMB |
| Software | mdadm, parted, ext4, smartmontools, systemd, Samba 4.22.11-Debian |

```mermaid
flowchart TD
  C["Authenticated LAN clients"] -->|"SMB"| N["nas01 · Debian 13 · CT 205"]
  SSD["Internal SSD · OS / LVM"] -->|"Container rootfs"| N
  subgraph H["pve3080 · host-managed storage"]
    subgraph USB["Dual-bay USB / UAS enclosure"]
      A1["Drive A · partition 1 · 2 TB"]
      A2["Drive A · partition 2 · 2 TB"]
      B1["Drive B · partition 1 · 2 TB"]
      B2["Drive B · partition 2 · 2 TB"]
    end
    A1 --> R["md0 · RAID 1"]
    B1 --> R
    R --> F["ext4 Family"]
    A2 --> S["ext4 Storage"]
    B2 --> M["ext4 Media"]
  end
  F -->|"Bind mount"| N
  S -->|"Bind mount"| N
  M -->|"Bind mount"| N
  N --> FS["Family · Personal"]
  N --> SS["Storage"]
  N --> MS["Media"]
```

Drive A is the replacement drive; drive B is the first validated drive. Hardware serial numbers, filesystem/array UUIDs and family account identifiers are intentionally omitted from this public case study. Commands containing placeholders are illustrative, not a copy-and-run deployment script.

## 2. Validate the replacement HDD

The initially supplied mismatched VX007 was returned and refunded. The replacement matched the requested VX016 model. Both drives completed an entire read-only block-device scan before repartitioning.

| Metric | Drive A (replacement) | Drive B (original) |
| --- | ---: | ---: |
| Power-on hours, before / after | 31,259 / 31,280 | 10,779 / 10,800 |
| Scan duration | 7 h 12 min 36 s | 6 h 57 min 32 s |
| Approximate mean read rate | 154.1 MB/s | 159.7 MB/s |
| Reported bad blocks | 0 | 0 |
| Critical SMART sector counters (reallocated, pending, offline uncorrectable) | 0 before and after | 0 before and after |

The replacement scan ran as a transient systemd service independent of the browser terminal:

```bash
# Historical command; verify disk identity before any diagnostic.
systemd-run --unit=hdd016-zw-scan "$(command -v badblocks)" -b 4096 -sv /dev/sdb
journalctl -u hdd016-zw-scan -a -o cat --no-pager | tr '\r' '\n' | tail -n 10
```

The journal reported zero bad blocks and successful service termination. The USB bridge still prevented complete SMART error/self-test log retrieval, so SMART PASSED was attribute-based. The second drive has considerably more operating hours; neither scan guarantees future reliability. No destructive full-surface write test was performed.

## 3. Capacity design and RAID implementation

Each HDD was split into two GPT partitions. The first partition of each disk is 1,999,999,336,448 bytes; the second is 2,000,785,768,448 bytes.

| Volume | Layout | Nominal usable capacity | Protection |
| --- | --- | ---: | --- |
| Family (also Personal share) | RAID 1 across both first partitions | 2 TB | One member failure tolerance after successful synchronisation, subject to recovery conditions |
| Storage | Drive A second partition | 2 TB | None |
| Media | Drive B second partition | 2 TB | None |
| Total | 8 TB raw | 6 TB nominal (~5.46 TiB before filesystem overhead) | Only Family is mirrored |

The three mounted ext4 filesystems each reported approximately 1.8 TiB in df. Personal and Family share the same capacity; they are not separate 2 TB volumes. The 6 TB figure is not fully redundant.

The internal SSD was identified separately from both HDDs. Stable /dev/disk/by-id paths were used for partitioning and array creation rather than relying on changing /dev/sdX names. The first partitions were marked RAID; the second partitions were formatted separately. The array was created as RAID 1, named family, metadata 1.2, with an internal write-intent bitmap.

Illustrative record of the implemented layout (destructive commands deliberately not provided as a runnable block):

- GPT partition boundaries: 1 MiB to 1907349 MiB, then 1907349 MiB to end of each disk.
- mdadm array: /dev/md0, two first partitions, level 1, internal bitmap.
- ext4 labels: Family on md0, Storage on drive A partition 2, Media on drive B partition 2.
- All three ext4 filesystems were created with a zero per cent reserved-block setting for data-only use; free capacity should still be monitored.

The mdadm configuration was backed up, the array definition saved from mdadm --detail --scan and initramfs regenerated. The initramfs command reported that ESP synchronisation was skipped because /etc/kernel/proxmox-boot-uuids was absent; boot recovery has not yet been tested, so the warning is recorded rather than treated as a proven boot failure or success.

## 4. Persistent host mounts and unprivileged LXC

The three filesystems were mounted on the host using filesystem UUIDs, not mutable block device names. The original /etc/fstab was backed up.

```fstab
UUID=<family-uuid>  /srv/nas/family   ext4 defaults,nofail,x-systemd.device-timeout=30s 0 2
UUID=<storage-uuid> /srv/nas/storage  ext4 defaults,nofail,x-systemd.device-timeout=30s 0 2
UUID=<media-uuid>   /srv/nas/media    ext4 defaults,nofail,x-systemd.device-timeout=30s 0 2
```

findmnt --verify reported zero errors. A stale systemd configuration warning was addressed with systemctl daemon-reload. All three filesystems mounted successfully.

A data subdirectory was created inside each mounted filesystem after checking mountpoint status. With the observed unprivileged mapping (container IDs 0–65535 mapped to host IDs 100000–165535), container UID/GID 1000 maps to 101000 on the host. Initial data-directory ownership was set accordingly. The container was stopped before adding these bind mounts:

```bash
pct set 205 -mp0 /srv/nas/family/data,mp=/srv/nas/family \
  -mp1 /srv/nas/storage/data,mp=/srv/nas/storage \
  -mp2 /srv/nas/media/data,mp=/srv/nas/media
```

The container restarted; df -hT inside it confirmed all three ext4 mounts. A nesting suggestion from systemd 257 was not acted upon because the service worked without enabling nesting. Local create/read/delete tests passed on each volume.

### Avoid silent writes to the host SSD

The nofail mount option avoids making a missing external filesystem a mandatory host boot dependency. To prevent NAS startup against empty underlying SSD directories, a systemd drop-in was installed at /etc/systemd/system/pve-container@205.service.d/nas-mounts.conf:

```ini
[Unit]
RequiresMountsFor=/srv/nas/family /srv/nas/storage /srv/nas/media

[Service]
ExecStartPre=/usr/bin/mountpoint -q /srv/nas/family
ExecStartPre=/usr/bin/mountpoint -q /srv/nas/storage
ExecStartPre=/usr/bin/mountpoint -q /srv/nas/media
```

The drop-in was confirmed with systemctl cat and normal container startup succeeded. The missing-mount failure path has not been exercised. This is an intentional fail-closed design: a missing non-redundant volume can prevent NAS startup even if the mirrored Family data survive. It is not a runtime guarantee against every USB disconnection scenario.

## 5. Family access control

Four individual Linux/Samba accounts were configured, including three additional non-login Linux accounts. All belong to nasfamily. Samba passwords were set interactively and verified through the account listing; no passwords were recorded.

| Share | Administrator account | Other family accounts | Backing volume |
| --- | --- | --- | --- |
| Family | Read/write | Read/write | RAID 1 |
| Personal | Own directory only via SMB | Own directory only via SMB | RAID 1 |
| Media | Read/write | Read only | Drive B |
| Storage | Read/write | Denied | Drive A |
| Shared (temporary) | Read/write | Denied by configuration | Internal SSD |

The administrator's ordinary SMB account is not equivalent to host/container root; root can access private directories. Privacy is provided by permissions, not encryption.

| Container path | Owner / group (anonymised) | Mode |
| --- | --- | --- |
| /srv/nas/family | root:nasfamily | 0750 |
| /srv/nas/family/shared | admin:nasfamily | 2770 |
| /srv/nas/family/personal | root:nasfamily | 0710 |
| /srv/nas/family/personal/individual | respective user:primary group | 0700 |
| /srv/nas/media | admin:nasfamily | 2750 |
| /srv/nas/storage | admin:primary group | 0770 |

Setgid on shared directories supports group inheritance; the shared file masks maintain collaborative access. Individual directories prevent other ordinary Linux users from reading or traversing private folders. The table uses admin as an alias for the actual account.

Samba retained the standalone configuration, guest rejection, SMB2_02 minimum, lo/eth0 interface binding and IPv4 LAN/loopback host allowlist from the preparation stage. The new share policy is recorded below, using the anonymised admin account:

```ini
[Family]
   path = /srv/nas/family/shared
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
   read only = no
   guest ok = no
   valid users = @nasfamily
   create mask = 0600
   directory mask = 0700
   follow symlinks = no

[Media]
   path = /srv/nas/media
   read only = yes
   guest ok = no
   valid users = @nasfamily
   write list = admin
   create mask = 0640
   force create mode = 0640
   directory mask = 0750
   force directory mode = 2750

[Storage]
   path = /srv/nas/storage
   read only = no
   guest ok = no
   valid users = admin
   create mask = 0660
   directory mask = 0770
```

All shares were configured as browseable. The temporary Shared stanza remains active until its contents are checked. Share visibility is not access authorisation. The active configuration was backed up as smb.conf.bak-family, the staged replacement passed testparm, and smbd was restarted and confirmed active. The existing GnuTLS compatibility warning was recorded; encryption is not claimed. Network perimeter and IPv6 denial tests remain outstanding.

## 6. Validation evidence

### Local and Windows checks

- Before applying the final family-specific share layout, the operator confirmed Windows create/edit/delete tests on all four then-available shares using the administrator account.
- All four users passed local create/read/delete tests in their own private directories.
- Selected local cross-user private-directory access attempts were denied in both directions between the administrator and one family user, and from another account to both of those private directories.
- The final Samba configuration passed testparm and systemctl is-active smbd returned active.

### SMB protocol checks after applying the family configuration

One non-administrator family account was tested via smbclient on loopback. This exercises SMB authentication and share permissions without Windows credential-session conflicts; it does not replace remote client testing.

| Test | Observed result |
| --- | --- |
| Authentication and share listing | Successful; Family, Personal, Media, Storage, Shared and IPC$ listed |
| SMB1 | Client reported SMB1 disabled |
| Storage tree connection | tree connect failed: NT_STATUS_ACCESS_DENIED |
| Personal listing | Successful, empty directory |
| Family mkdir / ls / rmdir | Test directory appeared in listing; no deletion error reported |
| Media listing | Successful |
| Media mkdir | NT_STATUS_ACCESS_DENIED making remote directory |

Representative commands (substitute an existing account; enter password when prompted):

```bash
pct exec 205 -- smbclient -L //127.0.0.1 -U <family-user>
pct exec 205 -- smbclient //127.0.0.1/Storage -U <family-user> -c 'ls'
pct exec 205 -- smbclient //127.0.0.1/Personal -U <family-user> -c 'ls'
pct exec 205 -- smbclient //127.0.0.1/Family -U <family-user> -c 'mkdir Test-Access; ls; rmdir Test-Access'
pct exec 205 -- smbclient //127.0.0.1/Media -U <family-user> -c 'ls'
pct exec 205 -- smbclient //127.0.0.1/Media -U <family-user> -c 'mkdir Test-Access'
```

The Personal listing alone does not prove correct per-user path substitution or cross-user isolation over SMB. Those tests, other family account SMB tests, actual file-read tests for Media, shared-file collaboration and the administrator write exception under the final policy remain to be completed.

## 7. RAID synchronisation and thermal observations

Latest recorded snapshot on 12 December:

```text
md0 : active raid1 sdc1[1] sdb1[0]
      1952992256 blocks super 1.2 [2/2] [UU]
      [===========>.........]  resync = 57.7% (1127289088/1952992256) finish=116.8min speed=117744K/sec
      bitmap: 9/15 pages [36KB], 65536KB chunk
```

Both members were active; initial synchronisation was still running. The estimated remaining time was approximately 1 h 57 min and could vary. This is not evidence that full redundancy has already been achieved.

Thermal observations with both disks installed during resync:

| Observation | Drive A | Drive B |
| --- | ---: | ---: |
| Fan off | 41 °C | 40 °C |
| Later fan off | 40 °C | 40 °C |
| External extraction fan running | 36 °C | 36 °C |
| Latest reading | 34 °C | 34 °C |

The measured reduction from the first fan-off snapshot was 7 °C and 6 °C respectively. This supports retaining the existing fan; workload and ambient temperature were not controlled, so it is not a controlled cooling benchmark. No further hardware purchase was required.

Read-only operational checks on the host:

```bash
cat /proc/mdstat
mdadm --detail /dev/md0
findmnt /srv/nas/family
df -hT /srv/nas/family /srv/nas/storage /srv/nas/media
# Verify current disk identity before selecting /dev/sdX.
for disk in sdb sdc; do
  echo "=== $disk ==="
  smartctl -A -d sat /dev/$disk | grep Temperature_Celsius
done
pct exec 205 -- systemctl is-active smbd
```

## 8. Risk, acceptance criteria and next steps

- [x] Both correct HDDs identified; full read-only scans passed.
- [x] RAID 1 created; both members active and initial resync progressing.
- [x] Three ext4 mounts configured and verified; unprivileged container integration operational.
- [x] Four family accounts provisioned; local private-directory tests passed.
- [x] Initial SMB policy tests passed for one non-administrator.
- [ ] Confirm initial RAID resync complete, inspect mdadm detail and both drives' SMART attributes.
- [ ] Complete final SMB permission matrix, per-user path/isolation and remote LAN tests.
- [ ] Inspect and retire temporary SSD-backed Shared share without deleting unverified data.
- [ ] Controlled host reboot after resync; verify automatic assembly, correct mounts, LXC startup and Samba recovery.
- [ ] Safely test missing-mount startup protection and recovery; do not disconnect live USB storage merely to demonstrate failure.
- [ ] Establish an independent backup of important files and test restoration before relying on the NAS as their sole working location.
- [ ] Optional follow-up: integrate disk health, capacity, RAID and service monitoring into existing Prometheus/Grafana infrastructure; assess signing/encryption and network restrictions.

RAID is not a backup. Both disks share an enclosure, USB path and power source. Deletion, ransomware, filesystem corruption, theft and simultaneous failure are not covered by mirroring. Proxmox container backups do not include the bind-mounted HDD data; the data require a separate backup process. No degraded-array recovery test has been performed, and no recovery guarantee is claimed.

## 9. Learning outcomes

This deployment demonstrates practical storage troubleshooting, distinguishing physical disk identity from device enumeration, partition and capacity planning, Linux software RAID, persistent mounts, systemd service dependencies, unprivileged container ID mapping, SMB authentication and filesystem permissions. Testing both permitted and denied operations is more meaningful than merely checking that a service is running.

These are directly relevant to entry-level IT support, Linux administration and infrastructure roles. The existing host was reused and no unnecessary platform expansion was introduced.

**Conclusion:** The storage and file-serving architecture is operational. Final acceptance is deliberately deferred until synchronisation, the remaining access-control tests, persistence and backup checks have been recorded.
