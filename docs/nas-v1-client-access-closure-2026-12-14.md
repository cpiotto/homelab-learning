# NAS V1 — client access, iOS troubleshooting and project closure

**Date:** 14 December 2026  
**Status:** Core V1 accepted within the tested scope; remaining client onboarding and capacity/resilience improvements recorded as follow-up work.

This is the final implementation-stage report, following the [RAID and Samba deployment](nas-raid1-samba-deployment-2026-12-12.md) and [operational validation, recovery and monitoring](nas-v1-validation-backup-monitoring-2026-12-13.md). It records the additional evidence collected on 14 December rather than repeating the earlier deployment procedures.

## 1. Objective and architecture

Deliver authenticated, access-controlled family storage on the existing Proxmox infrastructure, verify client interoperability, and demonstrate recoverability of important data. Resolve the iOS write failure without relaxing private-directory permissions or introducing another service.

| Component | Implemented configuration |
| --- | --- |
| Host | pve3080, Dell OptiPlex 3080 Micro, i5-10500T, 16 GB RAM |
| File server | nas01, Debian 13, unprivileged LXC 205, 2 vCPU, 2 GiB RAM, 8 GiB SSD rootfs |
| Storage | Two 4 TB Seagate SkyHawk ST4000VX016 drives in a shared USB enclosure |
| Family and Personal | Host-managed mdadm RAID 1, ext4, approximately 2 TB nominal usable capacity |
| Media and Storage | Independent ext4 volumes, approximately 2 TB nominal each; no mirroring |
| Client protocol | Samba 4.22.11-Debian, SMB 3.1.1 observed on Windows and iPhone |
| Recovery | Proxmox container backups, versioned family data copies and host configuration archive on a separate Lenovo NFS destination |
| Monitoring | Node Exporter, SMART collector, Prometheus and Grafana |

```mermaid
flowchart LR
    W[Windows workstation] <-->|SMB| N[Debian 13 / LXC 205]
    I[iPhone Files] <-->|SMB| N
    N --> F[Family and Personal / RAID 1]
    N --> M[Media / single disk]
    N --> S[Storage / single disk]
    F --> B[Daily rsync snapshots / Lenovo NFS]
    N --> V[Daily vzdump / Lenovo NFS]
    H[Proxmox host configuration archive] --> B
    F --> P[Node Exporter / Prometheus]
    B --> P
    P --> G[Grafana]
```

The actual client addresses, account names and personal media are omitted from this public report. The full storage layout and mount safeguards are covered in the earlier reports.

## 2. Final access policy

The four Samba accounts and their membership of the Linux group `nasfamily` were confirmed using `pdbedit -L` and `getent group nasfamily`. The active share definitions were checked using `testparm -s`. The temporary Shared export had already been retired.

| Share | Administrative SMB account | Other family accounts | Backing path inside LXC |
| --- | --- | --- | --- |
| Family | Read/write | Read/write | /srv/nas/family/shared |
| Personal | Own directory only | Own directory only | /srv/nas/family/personal/%u |
| Media | Read/write | Read only | /srv/nas/media |
| Storage | Read/write | Denied | /srv/nas/storage |

| Directory | Owner/group (anonymised) | POSIX mode |
| --- | --- | --- |
| Family shared | admin:nasfamily | 2770 |
| Personal parent | root:nasfamily | 0710 |
| Each Personal directory | individual:primary group | 0700 |
| Media | admin:nasfamily | 2750 |
| Storage | admin:primary group | 0770 |

The setgid bit on Family supports inheritance of the shared group. The Personal parent grants traversal, not directory listing, to family members; individual directories retain owner-only access. Samba expands %u to the authenticated username. This is access control, not encryption or protection against privileged administrators.

The standalone server binds to loopback and eth0 and retains its IPv4 LAN/loopback allowlist. No permission widening, guest access or new network exposure was introduced during troubleshooting. External and IPv6 denial, and mandatory SMB encryption, have not been independently established.

### Representative checks on 14 December

| Test | Observed result |
| --- | --- |
| Non-admin Personal authentication and listing | Success |
| Non-admin Personal mkdir | Success; correct per-user directory and owner, mode 0700 |
| Non-admin local lookup of two other users' private directories | Permission denied |
| Non-admin Media listing | Success (empty directory; file-content read not demonstrated by this test) |
| Non-admin Media mkdir | NT_STATUS_ACCESS_DENIED |
| Non-admin Storage connection | NT_STATUS_ACCESS_DENIED |
| Non-admin Family mkdir | Success |
| Second non-admin entering and creating a subdirectory in the first user's Family test directory | Success |
| Administrative Media and Storage mkdir | Success |
| Administrative Personal mkdir using smbclient | Success |
| SMB maximum access query for administrator on Personal and Family | 0x1f01ff for both |
| Temporary test directory cleanup | Operator confirmed removal |

Representative read-only commands, run from the Proxmox host:

```bash
pct exec 205 -- pdbedit -L
pct exec 205 -- getent group nasfamily
pct exec 205 -- testparm -s
pct exec 205 -- sh -c 'ls -ld /srv/nas/family/personal /srv/nas/family/personal/*'
pct exec 205 -- smbstatus
```

These are representative positive and negative tests, not an exhaustive post-change access-control audit of every account and file operation.

## 3. Client onboarding

The Windows workstation already had Family, Media and Storage mapped. The existing connections were preserved and Personal was added. The operator confirmed access to all four shares.

| Drive | SMB share |
| --- | --- |
| F: | Family |
| P: | Personal |
| M: | Media |
| S: | Storage |

Windows example (replace the placeholder with the NAS address; select an unused drive letter):

```powershell
net use
net use P: \\<NAS-IP>\Personal /persistent:yes
```

The iPhone uses the built-in Files application, Browse > Connect to Server > Registered User. The direct share URL used during the successful test was `smb://<NAS-IP>/Personal`. Each family member must authenticate using their own account. No third-party client application is required for the validated iPhone workflow.

For future macOS onboarding, use Finder > Go > Connect to Server (Command-K) with the corresponding SMB URL. This procedure is planned, not validated on a MacBook in this session.

## 4. Incident: iOS reports Personal as read-only

**Symptom:** the iPhone could authenticate and list existing files, but saving a photo in Personal failed with OSStatus error -61; Files displayed Read-Only. Windows and loopback Samba access worked.

**Impact:** the intended cross-platform personal storage workflow was incomplete.

### Diagnostic sequence

1. Used `smbstatus` to confirm the iPhone and Windows sessions authenticated as the same user and negotiated SMB3_11. Signing information was present; encryption was not negotiated. The RDONLY directory handles were not proof that the share itself was read-only.
2. Confirmed the administrator could create a Personal directory using smbclient; the owner and mode 0700 were correct.
3. Checked that `streams_xattr.so` was present. Backed up smb.conf as smb.conf.pre-ios, added `vfs objects = streams_xattr` globally, validated with testparm and restarted smbd. The Save option temporarily became available, but photo export still failed with -61.
4. Compared the Family and Personal shares. The iPhone successfully created a directory in Family; a host-side ls confirmed it existed with mode 2770 and the expected group. Personal still showed limited write behaviour.
5. Queried SMB ACLs with `smbcacls --maximum-access`. Both share roots returned 0x1f01ff for the administrator despite different group permissions. This supported investigating client compatibility rather than weakening Linux access control.
6. Reconnected directly to the Personal share. Folder creation worked, but saving the photo still failed. Direct connection alone was insufficient.
7. Verified that fruit.so was installed. The queried per-client log contained no entries; no server-side error trace established a definitive low-level cause.
8. Backed up the streams-only configuration as smb.conf.pre-fruit and enabled both modules globally. Validated the new setting, then proceeded with service restart and client reconnection. The subsequent photo transfer succeeded.

### Final configuration

```ini
[global]
    vfs objects = fruit streams_xattr
```

The fruit module provides Apple SMB compatibility features; streams_xattr supports named streams using extended attributes. Both modules were already available, so no package installation was required. The change was made without modifying share access lists, user identities, groups or private directory modes.

The successful test used both modules and direct Personal connection. It is not known whether direct connection remains necessary after enabling fruit, nor which specific protocol operation caused the earlier failure.

### Validation evidence

| Test | Result |
| --- | --- |
| iPhone authentication and file enumeration | Pass |
| Family directory creation from iPhone | Pass, verified on server |
| Personal directory creation from iPhone using direct connection | Pass |
| Photo export with streams_xattr alone | Fail, OSStatus -61 |
| Photo export after enabling fruit plus streams_xattr | Pass, image displayed in Personal (779 KB) |
| Opening the same image from Windows P: | Pass, operator confirmed |
| Cleanup of three temporary directories | Pass, operator confirmed |

No private photo or screenshot is published. The test validates an actual file transfer from iOS through Samba to Windows, not simply service availability. Full post-change permission regression testing, macOS compatibility and Apple metadata backup/restore have not been separately demonstrated.

### Change control and rollback

The configuration backups were made before each compatibility change. If a later regression warrants rollback, first close open NAS files and inspect the backup; restoration of the earlier configuration requires administrator approval and will interrupt SMB clients on service restart.

```bash
# Read-only checks
pct exec 205 -- testparm -s
pct exec 205 -- systemctl is-active smbd
pct exec 205 -- ls -l /etc/samba/smb.conf.pre-ios /etc/samba/smb.conf.pre-fruit
```

The earlier backup is a recovery option, not a recommendation to revert the working configuration. Keep the current setting and avoid further tuning without evidence of a fault.

## 5. Backup and recovery closure

The [13 December recovery report](nas-v1-validation-backup-monitoring-2026-12-13.md) documents three complementary protection layers.

| Layer | Evidence and coverage |
| --- | --- |
| Container rootfs and Samba configuration | Proxmox vzdump, daily 04:00, stop mode, ZSTD, keep-last=7; bind mounts excluded |
| Family and Personal data | Daily 06:00 systemd timer and versioned rsync copies on separate Lenovo NFS; seven successful snapshots retained |
| Host configuration | Root-only compressed archive with mount, array, LXC, backup and monitoring configuration; archive integrity and inventory checked on 13 December |

The 13 December isolated CT 100 recovery exercise validated startup, Samba configuration, four accounts and loopback authentication. The test clone was destroyed after completion. This is recovery of the container application, not restoration of its bind-mounted data. On 14 December, pct list showed production CT 205 running and no CT 100; this agrees with the earlier documented cleanup.

Family sample recovery was independently tested using SHA-256, ownership and mode comparison. Retention and hard-link reuse were also tested on 13 December. These were sample-level tests, not full-volume disaster recovery.

On 14 December, the first scheduled Family backup was observed successfully completing at 06:00:01 GMT; the service was deactivated successfully and its next timer occurrence was 06:00 on 15 December. The operator confirmed the published snapshot directory:

```text
/mnt/pve/lenovo-backup/nas-family-backup/snapshot-2026-12-14_060000
```

Read-only operational checks:

```bash
systemctl list-timers nas-family-backup.timer
journalctl -u nas-family-backup.service --since 'today 05:55' --no-pager
cat /proc/mdstat
pct status 205
```

The earlier recovery tests and the first automatic backup predate the final Apple compatibility change. A new container backup containing that change has not yet been independently observed. Confirm the next scheduled vzdump includes the current smb.conf as part of normal maintenance. The host configuration archive and monitoring details remain documented in the previous report.

## 6. Acceptance, limitations and handover

**NAS V1 is complete for the defined learning and core operational scope.** No extra service, hardware purchase or redesign is needed to close this stage.

| Item | Status |
| --- | --- |
| Disk qualification, RAID synchronisation and reboot/mount recovery | Validated on 13 December |
| Missing-mount startup guard | Validated through controlled software test |
| Samba accounts, private directories and representative access matrix | Validated |
| Independent sample file recovery and isolated container recovery | Validated on 13 December |
| First scheduled Family backup | Observed successfully on 14 December |
| SMART / RAID / backup monitoring | Validated on 13 December |
| Windows and iOS file transfer | Validated on 14 December |
| Remaining family devices, including macOS and iOS, plus future Android client | Operational onboarding pending |
| Fresh scheduled container backup after Apple compatibility change | Routine verification pending |
| Physical disk-failure/rebuild and bare-metal recovery | Not tested |
| Full post-change access matrix and extended attribute recovery | Not exhaustively tested |

Important limitations:

- Only Family and Personal are mirrored and included in the family data backup. Media and Storage are independent, unprotected volumes.
- RAID is not a backup. The disks share one USB enclosure and power supply.
- The Lenovo NFS destination had approximately 128 GiB free during planning, with a conservative 50 GiB reserve plus margin and source-size checks. It cannot protect the entire 2 TB Family volume at full utilisation.
- Online versioned copies are neither immutable nor off-site; live rsync is not an application-consistent point-in-time snapshot.
- Existing dashboard thresholds are not configured alert notifications. Periodically review RAID health, SMART collection freshness, free space and successful backup age.
- Further client onboarding, separate offline/off-site protection and larger backup capacity can be planned without reopening the completed deployment stage. Do not store substantial irreplaceable data beyond the verified backup capacity.

## 7. Skills and lessons learned

This project demonstrates practical IT support and Linux infrastructure competencies: storage qualification, software RAID and ext4, persistent mounts, Proxmox LXC isolation, SMB authentication, POSIX permissions and ACL interpretation, least privilege, client troubleshooting, systemd scheduling, rsync, hash-based recovery verification and monitoring with Prometheus/Grafana.

The central troubleshooting lesson was to distinguish authentication, effective authorisation, directory creation and file-data transfer. Positive and negative tests ruled out broad permission changes; an incremental compatibility change followed by a real cross-platform transfer provided stronger evidence than a running service or an enabled Save button.

**Workflow completed:** Understand → Configure → Test → Document → Complete. Remaining risks and routine onboarding are recorded explicitly rather than expanding V1 indefinitely.
