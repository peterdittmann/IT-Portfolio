# Linux System Hardening Lab

I used my personal Ubuntu 24.04 workstation to practise basic Linux access controls, SSH configuration, firewall rules and service management. This was a limited hardening exercise, not a comprehensive security assessment.

## Baseline

I recorded the system identity, kernel and active user before changing settings.

![Initial system state](screenshots/project5-initial-state.png)

*Initial system state*

## Package updates

I updated installed packages using `apt`. This does not establish that every vulnerability was addressed.

![Package update output](screenshots/project5-system-update.png)

*Package update output*

## Administrative access

I created `secureadmin` as a non-root user with sudo privileges and checked group membership.

![Administrative user creation](screenshots/project5-user-creation.png)

*Administrative user creation*

## SSH

I configured `PermitRootLogin no`, retained password authentication for lab usability, checked configuration syntax and restarted SSH.

![SSH configuration](screenshots/project5-ssh-config.png)

*SSH configuration*

## Firewall

I allowed SSH before enabling UFW and configured it to deny other unsolicited incoming traffic.

![UFW rules](screenshots/project5-firewall.png)

*UFW rules*

## Services

I reviewed active services and disabled services I considered unnecessary. The original notes do not identify which services were disabled.

![Service review](screenshots/project5-services.png)

*Service review*

## File permissions

I reviewed sensitive file permissions including `/etc/shadow` using `ls -l`.

![File permission inspection](screenshots/project5-permissions.png)

*File permission inspection*

## Verification

I checked firewall status, user privileges and configuration after the changes. A remote login test, reboot persistence test and external exposure scan are not separately documented.

![Post-change validation](screenshots/project5-validation.png)

*Post-change validation*

## What I learned

Access changes can lock out an administrator. Checking SSH syntax and allowing the management connection before enabling a firewall are useful precautions. These checks are a starting point, not proof that the system is secure.

[Back to portfolio](../README.md)
