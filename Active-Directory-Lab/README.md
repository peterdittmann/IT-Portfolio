# Active Directory and Windows Support Lab

This was my first Windows domain lab. I wanted to understand how a workstation finds a domain controller, joins a domain and authenticates a user. This is a personal lab, separate from my newer [Proxmox Windows domain](../Home-Server-Lab/README.md).

## Environment

| Component | Configuration |
|---|---|
| Host | Ubuntu, QEMU/KVM with virt-manager |
| Server | Windows Server 2022 Standard (Desktop Experience), DC-01 |
| Client | Windows 10, WS-01 |
| Memory | 4 GB per VM |
| Domain | `corp.local` |
| Network | Virtual NAT network |

```text
Ubuntu / QEMU-KVM NAT network
  DC-01: AD DS and DNS
  WS-01: Windows 10, DNS -> DC-01, domain member
```

## Domain controller setup

I installed AD DS and DNS on DC-01 and promoted it into a new forest, `corp.local`.

![Server configuration](screenshots/project4-system-info.png)

*Server configuration*

![AD DS role installed](screenshots/project4-ad-installed.png)

*AD DS role installed*

## Users and groups

I created domain users and groups using Active Directory Users and Computers to practise centrally managed identities.

![Lab domain accounts](screenshots/project4-ad-users.png)

*Lab domain accounts*

## Client DNS and domain join

I pointed WS-01 at the domain controller for DNS, then joined `corp.local` using domain administrator credentials. I checked client-to-server communication after joining.

![Client DNS configuration](screenshots/project4-client-dns.png)

*Client DNS configuration*

![Domain join accepted](screenshots/project4-domain-join-success.png)

*Domain join accepted*

## Authentication and Group Policy

I signed in on WS-01 with a domain user account and configured domain password complexity through Group Policy Management. The policy configuration is documented; a separate password-policy enforcement test is not recorded.

![Domain user sign-in](screenshots/project4-domain-user-login.png)

*Domain user sign-in*

![Password complexity configuration](screenshots/project4-gpo-password-policy.png)

*Password complexity configuration*

## Verification

I checked connectivity, DNS resolution, domain membership and domain-user authentication.

![Network and DNS checks](screenshots/project4-network-validation.png)

*Network and DNS checks*

## What I learned

A working network connection does not guarantee that a client can locate AD services. DNS is one of the first things I would check when investigating a domain join or sign-in problem. My later [account lockout investigation](../Home-Server-Lab/docs/ad-user-provisioning-and-account-recovery.md) builds on this work in a different domain.

[Back to portfolio](../README.md)
