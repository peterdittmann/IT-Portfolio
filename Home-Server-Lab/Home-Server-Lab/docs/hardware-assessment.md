# Lenovo hardware assessment and validation

Environment: Personal homelab — initial deployment

## Starting state

| Component | Configuration |
| --- | --- |
| System | Lenovo 10A8S00200 |
| CPU | Intel Core i5-4570 @ 3.20 GHz, 4 cores / 4 threads |
| RAM | 8 GB DDR3-1600, 2 × 4 GB Hynix |
| Disk | Seagate ST500DM002-1SB10A, 500 GB |
| GPU | NVIDIA T1000 |
| Firmware / OS | UEFI / Windows 10 Pro |

## No-display troubleshooting

Fans, power LED and keyboard power were present, but the monitor reported `No Signal`. These observations did not prove POST had completed, but made the display path worth checking first. The monitor was connected to the motherboard DisplayPort. I found an installed NVIDIA T1000 and moved the connection to its Mini DisplayPort output using an appropriate cable. Video returned and the machine booted normally.

![Installed GPU and motherboard](../images/lenovo-motherboard.jpg)

## Hardware inventory

I used `msinfo32` to check the CPU, RAM, firmware and Windows version. Virtualization was initially disabled in firmware.

![System information](../images/system-information.png)

```powershell
Get-CimInstance Win32_PhysicalMemory |
    Select-Object DeviceLocator, Manufacturer, PartNumber, Capacity, Speed
Get-CimInstance Win32_DiskDrive |
    Select-Object Model, Size, Status
```

The two Hynix HMT451U6AFR8C-PB modules each reported 4 GB at 1600. The disk reported 500105249280 bytes and status `OK`.

![PowerShell inventory](../images/powershell-hardware-inventory.png)

Disk Management showed approximately 465 GB usable capacity, a 100 MB EFI partition and a 548 MB recovery partition.

![Disk Management](../images/disk-management.png)

After shutting down and disconnecting power, I inspected the four DIMM slots, drive cage, SATA connections, PCIe expansion and cabling. Two memory slots were free.

![Internal overview](../images/lenovo-internal-overview.jpg)

![Drive cage](../images/lenovo-drive-cage.jpg)

## Upgrade and verification

I added two 4 GB Gigastone DDR3-1600 modules alongside the original Hynix modules. UEFI and Windows detected 16 GB. I retained the existing HDD and deferred an SSD upgrade.

![UEFI memory detection](../images/Uefi-16gb-memory.jpg)

Windows Memory Diagnostic ran two passes. Event ID 1201 reported no memory errors.

![Memory diagnostic result](../images/Windows-memory-diagnostic-pass.png)

I enabled Intel VT-x and VT-d in UEFI. System Information subsequently reported VM monitor mode extensions, SLAT, firmware virtualization and DEP as enabled or available.

![Virtualization readiness](../images/Virtualization-enabled.png)

## Disk health

I used smartmontools rather than relying solely on the Windows disk status. The recorded SMART values were:

| Attribute | Result |
| --- | --- |
| Reallocated sectors | 0 |
| Reported uncorrectable | 0 |
| Current pending sectors | 0 |
| Offline uncorrectable | 0 |
| UDMA CRC errors | 0 |
| Power-on hours | ~10,272 |
| Temperature | 34 °C |

The SMART error log contained no recorded errors. An extended self-test completed without error and no first-error LBA was reported.

![Extended SMART test](../images/Hhd-smart-extended-test.png)

## Outcome and limitations

The machine was suitable for the initial lab deployment. The tests did not guarantee future disk or memory reliability. I planned backups and a future SSD upgrade rather than treating the older HDD as the only copy of important data.

[Next: Proxmox deployment](proxmox-initial-deployment.md) · [Project overview](../README.md)
