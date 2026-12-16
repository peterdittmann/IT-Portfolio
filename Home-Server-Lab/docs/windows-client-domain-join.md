# Windows 11 client deployment and domain join

**Environment:** Personal Proxmox homelab  
**Status:** Domain joined; machine trust and standard domain-user authentication verified.

## Objective

I wanted to verify that a Windows workstation could discover my domain controller, join the domain and maintain a working trust relationship.

## Environment

| Component | Configuration |
|---|---|
| Hypervisor | Proxmox VE 9.2 |
| VM | 103, `win11-client` |
| Hostname | `WIN11-CLIENT` |
| OS | Windows 11 Pro |
| Memory | 4 GiB |
| Network | Red Hat VirtIO Ethernet adapter, `vmbr0` |
| IPv4 observed | `192.168.1.64/24` via DHCP |
| Gateway / DHCP | `192.168.1.254` |
| Domain controller | `DC-01`, `192.168.1.12` |
| Domain | `ad.seasonandsavour.com` |
| Initial local account | `LabAdmin` |

## Deployment and DNS troubleshooting

I installed Windows 11 Pro, completed local-account setup and verified the VirtIO network interface. `ipconfig /all` showed DHCP addressing and household DNS settings. Both the gateway and domain controller responded to connectivity tests.

Explicit DNS queries against `192.168.1.12` resolved the AD domain A record and LDAP domain-controller SRV record. Default `nslookup` queries instead selected ISP-provided IPv6 resolvers and returned non-existent-domain responses for the private AD zone.

I configured IPv4 DNS to use `192.168.1.12` and adjusted IPv6 DNS settings through the network adapter interface. `Get-DnsClientServerAddress` then showed the AD DNS server for IPv4 and no IPv6 DNS server addresses. Default queries resolved the domain and LDAP SRV record through the DC. IPv6 itself was not disabled; the wider household IPv6 DNS design remains a follow-up item.

## Domain join and verification

Using System Properties (`sysdm.cpl`), I joined the client to `ad.seasonandsavour.com` with domain administrator credentials. Windows accepted the join and requested a restart.

```powershell
Test-ComputerSecureChannel
# True
(Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters').Domain
# ad.seasonandsavour.com
```

The secure-channel result verified machine trust at the time of testing. The registry value is supporting evidence of the primary DNS suffix, not a standalone membership test.

![Domain join accepted](../images/client-08-domain-join-restart-required.png)

![Secure channel verified after restart](../images/client-10-secure-channel-verified.png)

## Subsequent validation

On December 12, 2026, I verified standard domain-user authentication using `amorgan`, investigated a controlled account lockout and verified restored access through `whoami` and Kerberos tickets. See the [account recovery case study](ad-user-provisioning-and-account-recovery.md) and [evidence index](ad-account-recovery-evidence.md).

## Remaining work

- Capture the live client computer object in AD Users and Computers if not already documented.
- Expand OUs and security groups; test a custom GPO and SMB/NTFS permissions.
- Investigate the separate `Get-CimInstance Win32_ComputerSystem` error `Invalid class (0x80041010)`. This did not prevent secure-channel validation and has not been diagnosed or repaired.

[CIM error evidence](../images/client-09-cim-verification-error.png) · [Additional deployment screenshots](../images/) · [Home Server Lab](../README.md)
