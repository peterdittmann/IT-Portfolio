# Windows Server 2022 and Active Directory deployment

**Environment:** Personal Proxmox homelab  
**Status:** AD DS and DNS deployed and validated; Windows client subsequently joined.

## Objective

I wanted a Windows domain where I could practise account administration, DNS troubleshooting and endpoint support. I established a working standalone server before adding directory services.

## Environment

| Component | Configuration |
|---|---|
| Host | Lenovo, i5-4570, 16 GB DDR3-1600, 500 GB HDD |
| Hypervisor | Proxmox VE 9.2 |
| LAN / bridge | `192.168.1.0/24`, `vmbr0` |
| Gateway / Proxmox / AdGuard | `192.168.1.254` / `192.168.1.10` / `192.168.1.11` |
| VM | 102, `dc01` |
| Hostname | `DC-01` |
| OS | Windows Server 2022 Standard Evaluation, Desktop Experience |
| Resources | 2 vCPU, 4 GB RAM, 64 GB disk (`local-lvm`) |
| Virtual hardware | q35, OVMF/UEFI, VirtIO SCSI Single, VirtIO NIC, TPM 2.0 |
| Static IPv4 | `192.168.1.12/24` |

![VM hardware configuration](../images/windows-domain/dc01-proxmox-hardware.png)

## Installation and driver troubleshooting

Windows Setup initially could not detect the virtual disk even though it was attached in Proxmox. I loaded the Windows Server 2022 x64 VirtIO SCSI driver from `vioscsi/2k22/amd64` on the attached driver ISO. The 64 GiB disk appeared and installation continued.

![Disk detected after driver installation](../images/windows-domain/windows-setup-storage-driver-loaded.png)

After installation, Device Manager showed an unrecognised Ethernet controller. I installed the VirtIO network driver and remaining guest components. Device Manager identified the Red Hat VirtIO Ethernet Adapter, previously unidentified virtual devices no longer showed warnings, and the server obtained a DHCP address without changing the virtual NIC model.

![VirtIO drivers validated](../images/windows-domain/03-virtio-drivers-validated.png)

## Standalone network baseline

The initial DHCP address was `192.168.1.64/24`. I checked connectivity and DNS before changing the configuration:

```cmd
ipconfig /all
ping 192.168.1.254
ping 192.168.1.11
nslookup google.com
```

The gateway and AdGuard responded and external name resolution worked. I renamed the server `DC-01`, set Mountain Time and ran Windows Update, which reported up to date after the required restarts.

The router DHCP pool began at `192.168.1.64`. I selected `192.168.1.12` outside that pool and checked for an obvious conflict using ICMP and the ARP table. These checks provided reasonable evidence, not a guarantee that the address was unused.

| Setting | Pre-promotion configuration |
|---|---|
| IPv4 | `192.168.1.12/24` |
| Gateway | `192.168.1.254` |
| DNS | `192.168.1.11` (AdGuard, standalone phase only) |
| DHCP | Disabled |

I repeated the network checks after assigning the static address. Connectivity and external DNS resolution still worked.

## Rollback point

I created the Proxmox snapshot `pre-ad-ds-baseline` before installing AD DS and DNS. This was a known-good standalone rollback point, not an independent backup.

## Domain controller promotion

I promoted DC-01 as the first domain controller in a new forest using a subdomain of a domain under my control.

| Setting | Configuration |
|---|---|
| Forest root | `ad.seasonandsavour.com` |
| NetBIOS | `AD` |
| DNS Server / Global Catalog | Enabled |
| Forest / domain functional levels | Windows Server 2016 |
| DNS delegation | Not created |

Prerequisite checks passed. A DNS delegation warning appeared because no delegation was being created in the parent zone.

## Validation

```powershell
whoami
Get-ADDomain
Get-ADForest
Get-Service DNS
Get-DnsClientServerAddress
nslookup ad.seasonandsavour.com
nslookup -type=SRV _ldap._tcp.dc._msdcs.ad.seasonandsavour.com
```

The administrator session was in the AD domain, the expected domain and forest existed, and DC-01 held the domain and forest FSMO roles. Forest mode and DNS application partitions matched the expected configuration.

DNS was running and the DC used its local DNS service after promotion. The domain resolved to `192.168.1.12`; the LDAP SRV record returned `DC-01.ad.seasonandsavour.com`. An initial SRV query failed because I entered the query incorrectly; correcting the syntax returned the expected record. Additional DC diagnostics were reported as passed in my original deployment notes.

## Subsequent work

- [Windows 11 deployment, DNS investigation and domain join](windows-client-domain-join.md)
- [Active Directory disaster recovery](active-directory-disaster-recovery.md)
- [Standard-user account lockout investigation and recovery](ad-user-provisioning-and-account-recovery.md)

## Remaining work

Verify DC DNS forwarding and external resolution, expand OUs and security groups, test custom Group Policy and SMB/NTFS permissions. The existing domain and client authentication tests do not establish that these additional tasks are complete.

## Evidence and lessons

[Windows deployment screenshots](../images/windows-domain/) · [Additional lab screenshots](../images/)

The most useful lesson was to distinguish virtual hardware, guest drivers, IP configuration and DNS before adding server roles. A failed diagnostic command can also reflect incorrect syntax rather than a service failure. Retesting after each change helped establish a reliable baseline.

[Home Server Lab](../README.md)
