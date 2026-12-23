# Windows domain lab — documentation index

This page previously contained my initial standalone Windows Server build notes. The domain has since been deployed and tested. The original notes remain available in this file's Git history; the current documentation is organised by task below.

## Deployment

- [Windows Server installation, VirtIO troubleshooting, networking and AD DS deployment](windows-server-ad-ds-deployment.md)
- [Windows 11 client deployment, DNS investigation and domain join](windows-client-domain-join.md)


## Employee lifecycle and Group Policy

- [Active Directory employee onboarding, transfer and offboarding](employee-lifecycle-management.md)
- [Simulated service desk requests](employee-lifecycle-tickets.md)
- [Onboarding checklist](employee-onboarding-checklist.md) · [Offboarding checklist](employee-offboarding-checklist.md)
- [Employee lifecycle screenshot evidence](employee-lifecycle-evidence.md)

## Support and recovery

- [AD security groups and departmental file services](ad-security-groups-and-file-services.md)
- [Shared folder access incident](shared-folder-access-incident.md) - [Support ticket](shared-folder-access-ticket.md) - [Screenshot evidence](file-services-evidence.md)
- [Account lockout investigation and recovery](ad-user-provisioning-and-account-recovery.md)
- [Simulated support ticket](ad-account-recovery-ticket.md)
- [Proxmox backup and isolated restore](proxmox-backup-restore.md)
- [Active Directory disaster recovery](active-directory-disaster-recovery.md)
- [Machine-account trust incident](machine-account-trust-recovery.md)

## Original deployment evidence

- [VM hardware](../images/windows-domain/dc01-proxmox-hardware.png)
- [VirtIO storage driver validation](../images/windows-domain/windows-setup-storage-driver-loaded.png)
- [VirtIO device validation](../images/windows-domain/03-virtio-drivers-validated.png)

[Current environment and remaining work](../README.md)
