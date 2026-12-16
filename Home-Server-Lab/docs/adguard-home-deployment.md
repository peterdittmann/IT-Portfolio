# AdGuard Home deployment and DNS validation

Environment: Personal homelab — initial deployment

## Overview

I deployed AdGuard Home in a dedicated Debian container so that my general-purpose Linux lab could remain disposable. I wanted to practise static addressing, DNS, service checks and client/server validation before changing household DNS.

## Configuration

| Setting | Configuration |
| --- | --- |
| CT ID / name | 101 / adguard |
| OS / type | Debian 13 / unprivileged LXC |
| Resources | 1 core, 512 MiB RAM, 512 MiB swap, 8 GiB disk |
| Storage / bridge | local-lvm / vmbr0 |
| IPv4 / gateway | 192.168.1.11/24 / 192.168.1.254 |

![Container configuration](../images/AdGuard/adguard-lxc-configuration.png)

## Pre-installation checks

```bash
ip addr
ip route
ping -c 4 192.168.1.254
ping -c 4 1.1.1.1
ping -c 4 google.com
ss -tulpn
apt update
apt upgrade
```

The static address, default route, gateway connectivity, external connectivity and DNS resolution were verified. I checked that port 53 was available before installing the application.

![Network configuration](../images/AdGuard/adguard-lxc-network-configuration.png)

![Connectivity checks](../images/AdGuard/adguard-preinstall-connectivity-validation.png)

## Installation and service checks

The installed application was AdGuard Home v0.107.79 under `/opt/AdGuardHome`.

```bash
/opt/AdGuardHome/AdGuardHome -s status
ss -tulpn
```

The service reported `service: running` and the expected listeners were present. DNS was configured on port 53 and local web administration on port 80 at `192.168.1.11`. The administration interface was not directly exposed to the Internet.

![Service and listener validation](../images/AdGuard/adguard-service-install-validation.png)

![Interface configuration](../images/AdGuard/adguard-interface-configuration.png)

## Client-side validation

From my Ubuntu workstation I queried the server directly before changing household DNS:

```bash
dig @192.168.1.11 google.com
```

The lookup succeeded and identified `192.168.1.11#53` over UDP. The matching query appeared in AdGuard's log from the workstation's address at the time, `192.168.1.86`.

![Client query](../images/AdGuard/adguard-client-dns-query-validation.png)

## Filtering test

I created a temporary custom filtering rule for `adguard-lab-test.invalid` and queried it directly:

```bash
dig @192.168.1.11 adguard-lab-test.invalid
```

The response was `0.0.0.0`, and the query log recorded the request as blocked by custom filtering rules. Using a controlled test hostname made the test repeatable.

![Blocked query evidence](../images/AdGuard/adguard-filtering-query-log.png)

## Results and limitations

| Check | Result |
| --- | --- |
| Static addressing and routing | Passed |
| DNS and gateway connectivity before installation | Passed |
| Service status and expected listeners | Passed |
| Direct client DNS query and matching log | Passed |
| Controlled filtering and blocked-query log | Passed |

The original notes do not confirm removal of the temporary filtering rule. This test establishes the documented DNS and filtering behaviour, not comprehensive household DNS coverage or failover.

The later Windows domain uses its own AD DNS server. See the [Windows client DNS investigation](windows-client-domain-join.md) for that separate configuration.

[Project overview](../README.md)
