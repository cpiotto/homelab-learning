# NAS service preparation — Debian LXC and Samba

**Date:** 6 December 2026  
**Status:** Temporary SSD-backed file service validated; permanent HDD storage pending.

## Objective and scope

Prepare an authenticated network file server while waiting for a replacement 4 TB HDD. Separate the service layer from the eventual redundant storage layer, reuse existing infrastructure and avoid modifying the validated HDD.

The earlier [HDD validation case study](nas-hdd-validation-2026-12-06.md) records the completed read-only scan (zero bad blocks, 6 h 57 min 32 s) and stable critical SMART attributes. The supplier replacement remains outstanding.

## 1. Architecture and capacity planning

```text
Windows workstation (192.168.1.126)
       | SMB 3.1.1 / authenticated LAN session
       v
nas01 — Debian 13, unprivileged LXC 205
192.168.1.211 (DHCP reservation)
       | Samba /srv/samba/shared
       v
pve3080 — internal SSD / local-lvm (temporary)
       |
       +-- Existing monitor01 and dns01 containers
       +-- USB enclosure / validated 4 TB HDD (not mounted into nas01)
           +-- Future second HDD and redundant storage
```

The host is a Dell OptiPlex 3080 Micro with an Intel Core i5-10500T and 16 GB installed RAM. The proposed permanent architecture is host-managed storage exposed to the unprivileged container through a mount point; this has not yet been implemented.

Pre-deployment checks:

```bash
pvesm status
free -h
pveam list local
pvesh get /cluster/nextid
pvesh get /cluster/nextid --vmid 205
```

| Resource | Observed |
| --- | --- |
| local-lvm available | approximately 122.5 GiB |
| local available | approximately 57.7 GiB |
| Host available RAM | 12 GiB |
| Host swap used | 12 KiB |
| Existing template | debian-13-standard_13.6-1_amd64.tar.zst |
| Selected CT ID | 205, availability checked |

ID 205 was selected to follow the existing infrastructure container numbering convention.

## 2. Create and start the container

Executed on the Proxmox host:

```bash
pct create 205 local:vztmpl/debian-13-standard_13.6-1_amd64.tar.zst \
  --hostname nas01 \
  --cores 2 \
  --memory 2048 \
  --swap 512 \
  --rootfs local-lvm:8 \
  --net0 name=eth0,bridge=vmbr0,ip=dhcp \
  --unprivileged 1 \
  --onboot 1
pct start 205
pct status 205
pct enter 205
```

Creation completed and the container reached running status. Proxmox issued a Systemd 257 warning suggesting nesting might be necessary. Nesting was deliberately not enabled because the required services worked without it. The root filesystem resides on the internal SSD, not the external HDD.

## 3. Network and package preparation

Executed inside nas01:

```bash
ip -br addr
ping -c 4 192.168.1.254
getent hosts deb.debian.org
apt update
apt upgrade -y
apt install samba -y
systemctl status smbd --no-pager
```

Evidence:

- IPv4: 192.168.1.211/24; global and link-local IPv6 addresses also assigned.
- Router ping: 4 transmitted, 4 received, 0% packet loss, 4.542 ms average RTT.
- DNS lookup returned Debian repository IPv6 addresses. This established name resolution, not independently verified IPv6 Internet reachability.
- APT downloaded 17 MB of repository metadata and reported 67 available upgrades. The repository release metadata changed from Debian 13.6 to 13.8; the upgrade completed without apparent errors in the supplied output. The installed point release was not independently queried.
- Samba started successfully, was enabled and reported ready to serve connections.
- A router DHCP reservation for 192.168.1.211 was configured against the container MAC address, confirmed by the operator. The MAC and global IPv6 address are omitted from this public document.

## 4. Authentication and filesystem permissions

A non-root Linux user and matching Samba account were created:

```bash
adduser cesar
id cesar
smbpasswd -a cesar
pdbedit -L
mkdir -p /srv/samba/shared
chown cesar:cesar /srv/samba/shared
chmod 770 /srv/samba/shared
ls -ld /srv/samba/shared
```

Observed evidence:

```text
uid=1000(cesar) gid=1000(cesar) groups=1000(cesar),100(users)
cesar:1000:
drwxrwx--- 2 cesar cesar 4096 Dec 6 20:37 /srv/samba/shared
```

Linux ownership and mode bits control local file access; the Samba account supplies SMB authentication. Passwords are not recorded. Future host bind mounts must account for the unprivileged LXC UID/GID mapping rather than assuming that host UID 1000 equals container UID 1000.

## 5. Samba configuration

The original configuration was backed up before editing:

```bash
cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
nano /etc/samba/smb.conf
```

An initial Shared section was added and checked. The default home and printer shares and guest-related settings were then reviewed and replaced with a minimal standalone configuration:

```ini
[global]
   workgroup = WORKGROUP
   server string = Homelab NAS
   server role = standalone server
   security = user
   map to guest = Never
   usershare allow guests = no
   server min protocol = SMB2_02
   interfaces = lo eth0
   bind interfaces only = yes
   hosts allow = 192.168.1.0/24 127.0.0.1
   hosts deny = ALL
   disable spoolss = yes
   load printers = no
   printing = bsd
   printcap name = /dev/null
   log file = /var/log/samba/log.%m
   max log size = 1000

[Shared]
   comment = Homelab NAS Test Share
   path = /srv/samba/shared
   browseable = yes
   read only = no
   guest ok = no
   valid users = cesar
   create mask = 0660
   directory mask = 0770
```

The intent was to limit access to the trusted IPv4 subnet, reject guest access, disable legacy SMB1 and remove unnecessary home/printer shares. Host access rules are not a substitute for firewall controls; external and IPv6 denial were not independently tested.

```bash
testparm -s
systemctl restart smbd
systemctl is-active smbd
```

Observed: `Loaded services file OK.`, `ROLE_STANDALONE`, and `active`. The GnuTLS weak-crypto compatibility warning was recorded; this is not evidence that the observed SMB connection used weak cryptography. Some default-valued settings are omitted from the compact testparm output.

## 6. Functional and security tests

Windows Explorer connected to:

```text
\\192.168.1.211\Shared
```

A directory named Test and a 16-byte file named hello.txt were created using the Windows client. Linux confirmed file ownership and contents:

```bash
ls -l /srv/samba/shared/Test
cat /srv/samba/shared/Test/hello.txt
```

```text
-rw-rw---- 1 cesar cesar 16 Dec 6 20:47 hello.txt
Homelab NAS Test
```

The file was deleted in Windows, and `ls -la /srv/samba/shared/Test` showed only the dot entries. This validates creation, writing, server-side reading and deletion for the authenticated user.

```bash
smbstatus
```

Observed session:

| Field | Evidence |
| --- | --- |
| Samba version | 4.22.11-Debian |
| Client | 192.168.1.126 |
| User / group | cesar / cesar |
| Dialect | SMB3_11 |
| Share | Shared |
| Share signing | AES-128-GMAC |
| Session signing | partial(AES-128-GMAC) |
| Encryption | Not negotiated |

Signing protects message integrity; encryption protects confidentiality. Mandatory signing and encryption were not tested or enforced as part of this phase.

The initial smbclient test returned command not found. The separate client package was then installed and the anonymous access test repeated:

```bash
apt install smbclient -y
smbclient //127.0.0.1/Shared -N -U ''
```

Observed:

```text
tree connect failed: NT_STATUS_ACCESS_DENIED
```

The anonymous attempt was denied at share connection. This is a positive negative test for this share, not proof of all network access controls.

## 7. Reboot recovery and locale troubleshooting

After the DHCP reservation:

```bash
# On pve3080, outside the container
pct reboot 205
pct enter 205
# Inside nas01
ip -br addr
systemctl is-active smbd
locale
```

The same nesting warning appeared on reboot. The container recovered with IPv4 192.168.1.211 and active Samba. Windows subsequently reopened the share without another credential prompt, consistent with credential/session reuse; anonymous access was already denied in the explicit test. Host reboot and cold-start recovery were not tested.

A locale warning had first appeared during adduser. The template initially provided only C, C.utf8 and POSIX while the shell requested en_US.UTF-8. The initial repair used:

```bash
dpkg-reconfigure locales
# Selected en_GB.UTF-8 and made it the default
export LANG=en_GB.UTF-8
locale
```

This fixed the current shell but the warning returned after reboot and re-entry. Both /etc/default/locale and /etc/locale.conf contained LANG=en_GB.UTF-8. The host shell reported en_US.UTF-8. Starting pct enter with LANG=en_GB.UTF-8 produced a Perl warning on the host, while the container locale then worked. This demonstrated the influence of the host environment.

An attempted `locale-gen en_US.UTF-8` generated only the already-enabled British locale. The successful fix enabled both locales in the container:

```bash
sed -i 's/^# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen
locale-gen
```

Observed:

```text
en_GB.UTF-8... done
en_US.UTF-8... done
Generation complete.
```

After re-entering normally, the shell reported LANG=en_US.UTF-8 with no warnings. The British default configuration was retained; both locale definitions are now available. The host configuration was not changed.

## 8. Validation and closure

| Test | Result |
| --- | --- |
| Container creation and start | Pass |
| LAN gateway and DNS | Pass |
| Repository access and package upgrade | Pass based on supplied output |
| Samba configuration syntax and service start | Pass |
| Authenticated Windows access | Pass |
| Directory/file creation, write, server-side read and delete | Pass |
| Ownership and mode 0660 for test file | Pass |
| SMB 3.1.1 and observed share signing | Confirmed |
| Anonymous share access | Denied |
| DHCP reservation and same IP after CT reboot | Pass |
| Samba recovery after CT reboot | Pass |
| Windows access after CT reboot | Pass |
| Locale warning on normal container entry | Resolved |

### Remaining work

- Obtain and independently validate the replacement HDD.
- Verify simultaneous disk visibility, stable identifiers, enclosure thermals and link behaviour.
- Select and configure permanent redundant storage; validate host-to-LXC mount permissions and ensure Samba cannot silently write to the SSD if the HDD mount is absent.
- Test permanent storage write integrity, performance, failure/recovery and independent backup/restore.
- Review firewall and IPv6/external access restrictions, signing/encryption policy, invalid named-user authentication and host cold-start recovery.
- Integrate storage monitoring with the existing monitoring stack as appropriate.

The service preparation phase is complete within its defined scope. The share remains temporary and SSD-backed; it is not ready for important files or bulk data. No HDD formatting, pool creation or permanent storage integration was performed.

## Rollback reference

If a future Samba configuration change fails, the saved original file can be restored after reviewing its default shares and access settings:

```bash
cp /etc/samba/smb.conf.bak /etc/samba/smb.conf
testparm -s
systemctl restart smbd
```

This is a rollback reference, not a procedure executed during the successful deployment. Restoring the original also restores its original access policy.

## Skills demonstrated

Proxmox resource planning and LXC provisioning, Linux package management, DHCP and DNS diagnostics, Samba authentication, filesystem ownership and permissions, least-privilege service configuration, SMB protocol inspection, positive and negative acceptance testing, service recovery and locale troubleshooting. These are practical skills relevant to IT support and junior infrastructure administration.
