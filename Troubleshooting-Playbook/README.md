# Windows Troubleshooting Playbook

I deliberately introduced six problems in a Windows 10 VM to practise using diagnostic results to decide what to check next. These are simulated support incidents, not production tickets.

## Environment

Ubuntu, QEMU/KVM with virt-manager, Windows 10, Command Prompt, Task Manager, Services, Network Settings and File Explorer.

## 1. No internet connectivity

Websites were unavailable. I checked the adapter and ran `ipconfig`; the adapter was disabled and the VM lacked a usable IP configuration. I enabled the adapter, ran `ipconfig /renew` and successfully pinged an external hostname. This confirmed connectivity and name resolution for that test, not every web service.

![Disabled adapter](screenshots/project3-no-internet.png)

*Disabled adapter*

![IP configuration failure](screenshots/project3-ipconfig-failure.png)

*IP configuration failure*

![Renewed IP configuration](screenshots/project3-ipconfig-renew.png)

*Renewed IP configuration*

![Successful external ping](screenshots/project3-ping-success.png)

*Successful external ping*

## 2. DNS resolution failure

`ping google.com` failed while `ping 8.8.8.8` succeeded. That narrowed the investigation to name resolution rather than total loss of connectivity. I corrected the DNS server setting and retested the hostname successfully.

![Hostname failure](screenshots/project3-dns-failure.png)

*Hostname failure*

![IP and hostname tests](screenshots/project3-ping-tests.png)

*IP and hostname tests*

![Corrected DNS settings](screenshots/project3-dns-settings.png)

*Corrected DNS settings*

![Successful hostname test](screenshots/project3-dns-success.png)

*Successful hostname test*

## 3. Slow startup

I inspected startup applications in Task Manager, disabled unnecessary entries and retested. I observed improved startup and lower load; no quantitative benchmark was recorded.

![Startup entries before](screenshots/project3-startup-before.png)

*Startup entries before*

![Startup entries after](screenshots/project3-startup-after.png)

*Startup entries after*

![Performance review](screenshots/project3-taskmanager-performance.png)

*Performance review*

## 4. Permission denied

I reproduced denied folder access, inspected the affected account permissions, applied the required permissions and confirmed the folder opened under that account.

![Access denied](screenshots/project3-access-denied.png)

*Access denied*

![Initial permissions](screenshots/project3-permissions-before.png)

*Initial permissions*

![Applied permissions](screenshots/project3-permissions-applied.png)

*Applied permissions*

![Successful folder access](screenshots/project3-folder-access.png)

*Successful folder access*

## 5. Print Spooler failure

Print jobs were stuck and the Print Spooler service was stopped. I restarted it and confirmed it was running. The lab notes report restored printing; physical output is not separately documented.

![Stopped service](screenshots/project3-spooler-stopped.png)

*Stopped service*

![Service restart](screenshots/project3-spooler-restart.png)

*Service restart*

![Running service](screenshots/project3-spooler-running.png)

*Running service*

## 6. Low disk space

I reviewed Windows storage settings after a low-space warning, removed unnecessary files and checked storage again. Available space increased and the warning cleared.

![Low-space warning](screenshots/project3-disk-warning.png)

*Low-space warning*

![Storage review](screenshots/project3-disk-full.png)

*Storage review*

![File cleanup](screenshots/project3-cleanup.png)

*File cleanup*

![Recovered disk space](screenshots/project3-disk-recovered.png)

*Recovered disk space*

## What I learned

Similar symptoms can have different causes. In the first network case the adapter was disabled; in the second, IP connectivity worked but name resolution failed. Testing these separately helped avoid changing unrelated settings. I try to reproduce the issue, inspect the relevant component, make a targeted change and retest the original symptom.

See also my [Windows IT Support Lab](../IT-Support-Lab/README.md) and [newer domain support work](../Home-Server-Lab/README.md).

[Back to portfolio](../README.md)
