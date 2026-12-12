# Active Directory — Account Lockout Investigation and Recovery

Completed December 12, 2026 · Guided personal homelab (not production experience).

I wanted to practise a common help desk incident: a domain user who cannot sign in. I used my Windows Server domain controller (DC-01) and Windows 11 client (WIN11-CLIENT) in Proxmox to reproduce a lockout, investigate it and restore access.

## Baseline

The test account, Alex Morgan (`amorgan`), was enabled, not locked out and had a non-expired password. Its listed AD group membership was Domain Users. I inspected Kerberos tickets on the client before testing. See [account status](../images/ad-account-recovery/01-account-status.png), [domain group membership](../images/ad-account-recovery/02-domain-group-membership.png) and [kerberos baseline 1](../images/ad-account-recovery/03-kerberos-baseline-1.png).

## Reproducing the issue

The default domain lockout threshold was zero. Rather than changing the entire domain, I created a temporary fine-grained password policy named `Lab-Lockout-Test`, with a threshold of five failed attempts, a ten-minute observation window and a ten-minute lockout duration. I assigned it directly to the test user and verified the resultant policy. My first creation command failed because I misspelled `LockoutObservationWindow`; correcting the parameter resolved the error.

Evidence: [default policy](../images/ad-account-recovery/05-default-policy.png), [parameter error](../images/ad-account-recovery/07-parameter-error.png), [resultant policy](../images/ad-account-recovery/10-resultant-policy.png).

```powershell
Get-ADUserResultantPasswordPolicy -Identity amorgan
```

## Investigation

After deliberately entering incorrect passwords on the client, I checked the account on DC-01. It remained enabled, but `LockedOut` was True and `BadLogonCount` was 5. The password was not expired.

```powershell
Get-ADUser -Identity amorgan -Properties Enabled,LockedOut,PasswordExpired,BadLogonCount,LastBadPasswordAttempt,PasswordLastSet | Select-Object Name,Enabled,LockedOut,BadLogonCount,LastBadPasswordAttempt,PasswordExpired,PasswordLastSet
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4740} -MaxEvents 5 | Select-Object TimeCreated,Id,Message | Format-List
```

Event 4740 identified the affected account and WIN11-CLIENT as the caller computer. This matched my controlled test. Evidence: [locked account](../images/ad-account-recovery/13-locked-account.png), [event 4740](../images/ad-account-recovery/14-event-4740.png).

## Recovery and verification

I unlocked the account rather than resetting its password because the existing password was valid.

```powershell
Unlock-ADAccount -Identity amorgan
```

The account was no longer locked, the bad logon count returned to zero and PasswordLastSet was unchanged. On the client, `whoami` returned `ad\amorgan` and `klist` showed newly issued Kerberos tickets. Event 4767 recorded the administrative unlock.

Evidence: [unlock verification](../images/ad-account-recovery/15-unlock-verification.png), [post unlock kerberos](../images/ad-account-recovery/16-post-unlock-kerberos.png), [event 4767](../images/ad-account-recovery/17-event-4767.png).

## Cleanup

I removed the test policy assignment, deleted the policy and checked that no fine-grained policies remained. The default domain password policy matched the original settings, including its zero lockout threshold. This restored the lab baseline; it is not a recommendation for production password policy.

Evidence: [policy cleanup](../images/ad-account-recovery/18-policy-cleanup.png).

## What I learned

An enabled account can still be locked out. Fine-grained password policies apply to users or global security groups, not directly to OUs. Unlocking and resetting passwords solve different problems. I also learned that `whoami` identifies the current user, whereas `klist` displays cached Kerberos tickets. I want to improve my understanding of how those tickets are used to access services.

In a real support environment I would verify the user's identity, follow recovery procedures and investigate recurring or suspicious lockouts before taking action. The client and server displayed different local times; the cause was not established.

[Full screenshot index](ad-account-recovery-evidence.md)
