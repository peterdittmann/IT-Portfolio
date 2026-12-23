# Lenovo Home Server Lab

I was given an older Lenovo desktop that wouldn't display video. After troubleshooting the display connection, I tested the hardware, upgraded the RAM and installed Proxmox. I've since used it to practise Linux administration, Windows domain support, DNS troubleshooting and backup recovery.

This is a personal homelab, not a production environment.

## Start here

| Case study | Result |
| --- | --- |
| [Employee onboarding, transfer and offboarding](docs/employee-lifecycle-management.md) | Provisioned a fictional user, corrected GPO drive mapping, verified role-based access changes and disabled the account |
| [Departmental file services and access recovery](docs/ad-security-groups-and-file-services.md) | Configured group-based SMB/NTFS access, tested departmental isolation and restored missing-group access |
| [AD account lockout and recovery](docs/ad-user-provisioning-and-account-recovery.md) | Reproduced a lockout, investigated Security events, restored access without a password reset |
| [Windows client domain join](docs/windows-client-domain-join.md) | Corrected DNS selection and verified the domain secure channel |
| [AD disaster recovery](docs/active-directory-disaster-recovery.md) | Restored two VMs on an isolated bridge and validated domain services |
| [Machine-account trust recovery](docs/machine-account-trust-recovery.md) | Repaired trust and verified it after reboot |
| [Plex playback troubleshooting](docs/plex-media-server-and-samsung-tv-troubleshooting.md) | Restored TV playback after changing its DNS resolver |

[Employee lifecycle requests](docs/employee-lifecycle-tickets.md) · [Onboarding checklist](docs/employee-onboarding-checklist.md) · [Offboarding checklist](docs/employee-offboarding-checklist.md) · [Lifecycle evidence](docs/employee-lifecycle-evidence.md)

[Account recovery ticket](docs/ad-account-recovery-ticket.md) · [Account recovery evidence](docs/ad-account-recovery-evidence.md)

[File access incident](docs/shared-folder-access-incident.md) · [File access ticket](docs/shared-folder-access-ticket.md) · [File services evidence](docs/file-services-evidence.md)

## Infrastructure

![Logical infrastructure overview](diagram/homelab-infrastructure.drawio.svg)

[Isolated recovery network](diagram/recovery-network.md)

## Current environment

Documented configuration as of December 2026; deployed guests are not necessarily powered on continuously.

| Component | Configuration |
| --- | --- |
| Host | Lenovo 10A8S00200, Intel i5-4570, 16 GB DDR3-1600, 500 GB Seagate HDD |
| Hypervisor | Proxmox VE 9.2; management 192.168.1.10/24 |
| Network | vmbr0, 192.168.1.0/24; gateway 192.168.1.254 |
| CT 100 | Debian 13 general-purpose lab; DHCP |
| CT 101 | AdGuard Home on Debian 13; 192.168.1.11; DNS TCP/UDP 53 |
| VM 102 | DC-01; Windows Server 2022; AD DS, DNS and lab SMB file shares; 192.168.1.12 |
| VM 103 | Windows 11 Pro; domain joined; DHCP; DNS points to DC-01 |
| CT 104 | Plex in Debian LXC; external media bind mount |
| vmbr1 | Isolated recovery bridge, no physical uplink |
| VM 106 / 107 | Restored domain controller and client; stopped after recovery testing |

The Windows domain is `ad.seasonandsavour.com`. Household IPv4 DNS uses AdGuard; the Windows domain client uses AD DNS. The recovery bridge is separate from the live LAN.

## Technical documentation

### Hardware and initial deployment

- [Hardware assessment and validation](docs/hardware-assessment.md)
- [Proxmox installation, updates, networking and first container](docs/proxmox-initial-deployment.md)
- [AdGuard Home deployment and DNS validation](docs/adguard-home-deployment.md)

### Windows administration

- [Windows Server and AD DS deployment](docs/windows-server-ad-ds-deployment.md)
- [Windows domain lab — earlier deployment notes](docs/windows-domain-lab.md)
- [Windows client domain join](docs/windows-client-domain-join.md)
- [Account provisioning and recovery](docs/ad-user-provisioning-and-account-recovery.md)
- [AD security groups and departmental file services](docs/ad-security-groups-and-file-services.md)
- [Shared folder access incident and recovery](docs/shared-folder-access-incident.md)
- [Simulated shared folder access ticket](docs/shared-folder-access-ticket.md)
- [File services screenshot evidence](docs/file-services-evidence.md)
- [Employee onboarding, transfer and offboarding](docs/employee-lifecycle-management.md)
- [Simulated employee lifecycle requests](docs/employee-lifecycle-tickets.md)
- [User onboarding checklist](docs/employee-onboarding-checklist.md)
- [User offboarding checklist](docs/employee-offboarding-checklist.md)
- [Employee lifecycle screenshot evidence](docs/employee-lifecycle-evidence.md)

### Recovery and other services

- [Proxmox backup and isolated restore](docs/proxmox-backup-restore.md)
- [AD disaster recovery](docs/active-directory-disaster-recovery.md)
- [Machine-account trust recovery](docs/machine-account-trust-recovery.md)
- [Recovery screenshots](images/recovery-2026-12-05/)
- [Plex deployment and troubleshooting](docs/plex-media-server-and-samsung-tv-troubleshooting.md)

## Verified milestones

| Test | Result |
| --- | --- |
| Hardware memory diagnostic and extended SMART test | Passed at initial deployment |
| Proxmox package updates | Completed after repository correction |
| AdGuard DNS and controlled filtering test | Passed |
| Windows domain join and secure channel | Verified |
| Isolated Windows VM restoration | Completed |
| Recovered machine trust, Kerberos, SYSVOL and NETLOGON | Verified |
| Recovery Group Policy processing | Verified; Default Domain Policy computer scope confirmed |
| Standard domain-user sign-in and Kerberos | Verified December 12 |
| Account lockout and unlock events 4740 / 4767 | Verified December 12 |
| Temporary fine-grained password policy | Removed; original domain policy unchanged |
| Departmental AD security groups and file shares | Three departmental OUs, global/domain-local security groups and SMB shares configured December 16–17 |
| Departmental permissions | SMB/NTFS permissions verified; authorized access and cross-department denial tested |
| Missing-group access incident | Access restored, fresh logon token verified and Finance file operations tested |
| Departmental user lifecycle | Finance onboarding, transfer to Operations and offboarding verified in December 2026 |
| Custom user Group Policy | Finance and Operations mappings verified after troubleshooting; IT mapping configured but not positively tested in this exercise |
| Offboarding validation | Disabled sign-in rejected; departmental membership removed; final matching SMB session count 0; both test files retained |

## Remaining work

- Test the IT drive-map preference with a standard IT user and regression-test departmental mappings.
- Extend user lifecycle exercises with additional access request and account recovery scenarios.
- Extend file-service validation with additional regression tests and a separate member-server design when resources allow.
- Improve independent backup redundancy and repeat recovery tests with a standard user.
- Investigate the separate CIM/WMI issue.
- Add monitoring and verify DNS forwarding configuration.

The underlying cause of the recovered machine trust failure was not conclusively established. Successful recovery testing does not establish production disaster recovery readiness.

[Back to portfolio](../README.md)
