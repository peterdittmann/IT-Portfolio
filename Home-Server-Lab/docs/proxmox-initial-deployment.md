# Proxmox initial deployment

Environment: Personal homelab — initial deployment

## Installation

After hardware validation, I replaced Windows with Proxmox VE on the Lenovo host. The initial management configuration was hostname `pve`, static address `192.168.1.10/24`, gateway `192.168.1.254`, and web interface `https://192.168.1.10:8006`. The default self-signed certificate produced a browser warning.

![Initial Proxmox summary](../images/Proxmox-Summary-Initial.png)

## Repository update failure

The first update returned `401 Unauthorized`. I identified the enterprise repository as the failing source rather than assuming a general connectivity problem. This lab has no paid subscription.

![Enterprise repository error](../images/Proxmox-enterprise-repo-401.png)

I enabled `pve-no-subscription`. A further 401 led me to the remaining enterprise Ceph source, which I disabled. The update then retrieved packages from Debian, Debian security and the Proxmox no-subscription repository and reported `TASK OK`.

![Repository correction](../images/Proxmox-repositories-fixed.png)

After rebooting, `uname -r` returned `7.0.14-16-pve`. This is the kernel observed at that milestone, not a claim about the latest available version.

## Network configuration

```bash
ip addr
ip route
```

The physical Ethernet interface was attached to `vmbr0`. The host address was `192.168.1.10/24` and the default route was `192.168.1.254` via `vmbr0`.

![Host addressing and routes](../images/Iproute-ipaddr.png)

## Storage investigation

`df -h` showed about 94 GB for the root filesystem despite a 500 GB disk. I used `lsblk` to inspect the underlying layout: EFI, 8 GB swap, 96 GB root and approximately 337 GB LVM-thin storage. The apparent missing capacity was accounted for by the thin pool.

![Block device layout](../images/Proxmox-storage-lsblk.png)

`local` provides directory-based storage for items such as templates and backups; `local-lvm` provides virtual disk storage. `df` does not show the thin pool as a conventional mounted filesystem.

## First Debian container

| Setting | Configuration |
| --- | --- |
| ID / name | 100 / debian-lab |
| Template | debian-13-standard_13.6-1_amd64.tar.zst |
| Type | Unprivileged LXC |
| Resources | 1 core, 512 MiB RAM, 512 MiB swap, 8 GiB disk |
| Storage / network | local-lvm / vmbr0 / DHCP |

I created this as a disposable Linux practice environment. At deployment it received `192.168.1.77/24` with the default gateway on `eth0`.

```bash
ip addr
ip route
ping -c 4 192.168.1.254
ping -c 4 1.1.1.1
ping -c 4 google.com
apt update
apt upgrade
free -h
df -h
```

The gateway, external IP and hostname tests passed. The sequence helped distinguish local connectivity, external routing and name resolution. Idle usage was approximately 34 MiB RAM and 713 MiB disk at that point.

## Headless administration

I moved the host near the network equipment and connected it by Ethernet. Administration is performed from another workstation using the Proxmox web interface, without a dedicated monitor or keyboard.

![Headless host](../images/Proxmox-headless-deployment.jpg)

![Remote management](../images/Proxmox-remote-management.jpg)

## Outcome

The host was updated, accessible remotely and able to run a Debian container with working network connectivity. The subsequent Windows and DNS deployments build on this baseline.

[AdGuard deployment](adguard-home-deployment.md) · [Windows Server deployment](windows-server-ad-ds-deployment.md) · [Project overview](../README.md)
