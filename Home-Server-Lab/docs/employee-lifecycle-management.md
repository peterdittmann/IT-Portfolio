# Active Directory employee lifecycle: onboarding, transfer and offboarding

**December 2026 | Personal Proxmox homelab**

I wanted to build on my [departmental file services lab](ad-security-groups-and-file-services.md) by working through the kinds of access requests an IT support technician might receive when an employee joins, changes departments or leaves. I used one fictional employee, Jamie Chen (`jchen`), and carried out the changes on my lab domain controller.

[Simulated service desk tickets](employee-lifecycle-tickets.md) · [Onboarding checklist](employee-onboarding-checklist.md) · [Offboarding checklist](employee-offboarding-checklist.md) · [Screenshot evidence](employee-lifecycle-evidence.md)

## Environment

| Component | Purpose |
| --- | --- |
| Proxmox VM 102 — DC-01 | Windows Server 2022, Active Directory, DNS and lab SMB shares |
| Proxmox VM 103 — WIN11-CLIENT | Domain-joined Windows 11 workstation; standard user testing |
| AD tools | Active Directory PowerShell, Group Policy Management |
| Client diagnostics | PowerShell, `whoami`, `gpresult`, `gpupdate`, `net use` |

Before changing the account, I verified AD DS, DNS and Netlogon services on DC-01, reviewed the OUs, groups and share permissions, and checked the workstation's domain secure channel, DNS resolution and TCP 445 connectivity.

The departmental folders were already set up with group-based share and NTFS permissions. I kept the existing access model rather than assigning permissions directly to Jamie.

| Department | Global role group | Domain-local resource group | Share | Drive |
| --- | --- | --- | --- | --- |
| Finance | `GG_Finance` | `DL_Finance_RW` | `\\DC-01\Finance` | F: |
| Operations | `GG_Operations` | `DL_Operations_RW` | `\\DC-01\Operations` | O: |
| IT | `GG_IT` | `DL_IT_RW` | `\\DC-01\IT` | I: |

This follows the AGDLP model: accounts join global role groups, which are nested in domain-local groups assigned resource permissions. Departmental groups have SMB Change and NTFS Modify permissions, while administrators retain Full Control. SYSTEM has full NTFS access. Drive mappings are a convenience, not an access-control boundary.

## 1. Onboard a Finance employee

I first searched AD for the username to avoid creating a duplicate. I used `Read-Host -AsSecureString` to enter the temporary password without putting the password in the command, then created Jamie's account with the Finance department, Finance Assistant title, the Finance OU and a first-logon password-change requirement.

I added `jchen` to `GG_Finance` and verified the account properties and direct group membership on DC-01. The initial `pwdLastSet` value was 0, which matched the first-logon change setting.

On the Windows 11 client, I signed in as Jamie rather than as a domain administrator. The token showed both `GG_Finance` and `DL_Finance_RW`. Using the Finance UNC path, I created a test file and read its contents. Access attempts to Operations and IT were denied.

![Finance provisioning and account verification](../images/user-lifecycle-2026-12-22/03-finance-account-created.png)

## 2. Automate department drive mappings

I created a user-side Group Policy Object named `LAB-User-Departmental-DriveMaps` and linked it to the Staff OU. Its child departmental OUs inherit the link.

In **User Configuration > Preferences > Windows Settings > Drive Maps**, I configured:

- F: to Finance, O: to Operations and I: to IT.
- Replace action and reconnect.
- Item-level targeting based on membership in the appropriate global role group.
- Remove this item when it is no longer applied, so an old mapping can be removed when a user changes departments.

The GPO uses Authenticated Users security filtering and no WMI filter. The per-drive filters determine which mapping is relevant to each user.

![Departmental drive-map preferences](../images/user-lifecycle-2026-12-22/05-department-drive-map-configuration.png)

### Troubleshooting: policy applied, but Finance drive missing

Initially, `gpresult` listed the new GPO as applied, and Jamie's user token contained the Finance groups. However, `net use` showed no mappings and F: did not exist in File Explorer or PowerShell.

I checked the original UNC path and could still read the Finance test file. That separated the drive-mapping problem from a share permission or network connectivity problem. A query of the Application log for Group Policy Drive Maps events returned no matching entries.

The GPO Settings report showed that the Finance item-level targeting rule had the correct group name but a blank SID. I reselected the groups through the security group object picker instead of relying on the typed names. I made that correction for the three departmental mappings.

After refreshing the user policy using `gpupdate /target:user /force`, F: appeared in `net use`. Reading the original test file through F: succeeded without a manual drive mapping.

![Policy applied but drive missing](../images/user-lifecycle-2026-12-22/07-gpo-applied-but-drive-missing.png)

![Finance mapping after correction and refresh](../images/user-lifecycle-2026-12-22/10-finance-mapped-drive-restored.png)

The blank SID and successful result after correction point to the targeting configuration as the issue. I did not collect a separate post-fix report of every populated SID.

## 3. Transfer Jamie to Operations

I updated Jamie's department to Operations and title to Operations Coordinator, moved the AD object to the Operations OU, removed `GG_Finance` and added `GG_Operations`. I verified the updated account and direct group memberships server-side.

The same directory account was retained. I did not grant direct permissions to either share or change their ACLs.

When I first refreshed user policy, F: was still mapped and O: was missing. The existing user's local security token still showed Finance groups. Direct Finance access was already denied and the Operations share listing succeeded without an error, so the server-side access and the client's visible drive mappings were not yet in agreement.

I signed the user out and signed back in, checked the fresh token with `whoami /groups`, and refreshed user policy. This time the Operations global and domain-local groups appeared, O: was mapped and F: was absent. I created and read a test file on O:, then confirmed the old Finance file and the IT share were denied.

![Operations access and denied Finance and IT](../images/user-lifecycle-2026-12-22/15-operations-access-and-restrictions.png)

![Only Operations remains mapped](../images/user-lifecycle-2026-12-22/16-only-operations-drive-mapped.png)

A policy refresh alone had not replaced the existing interactive logon token. Signing out and signing back in resolved the observed stale-token/mapping problem. A drive letter being present did not mean the user was still authorised to use its share.

## 4. Offboard the employee

On DC-01, I disabled the account, removed `GG_Operations` and moved the object to the Disabled Accounts OU. An initial move failed because I typed the parent OU as Labs instead of Lab; I corrected the path and verified the final location.

The account returned `Enabled: False` and only Domain Users in the direct membership query. I retained the account rather than deleting it.

I also checked SMB sessions for `AD\jchen`. Initially one existing session remained, with zero open files. After the workstation sign-out, a fresh sign-in attempt was rejected because the account was disabled. A final server-side session count returned 0. I did not have to force-close a session.

I checked both departmental test files on the server after offboarding. The Finance file was still 26 bytes and the Operations file was still 28 bytes. Disabling the user did not remove those files.

![Disabled Windows account sign-in attempt](../images/user-lifecycle-2026-12-22/18-disabled-sign-in-rejected.png)

![Final SMB session count and both retained files](../images/user-lifecycle-2026-12-22/19-final-session-and-data-check.png)

## Results

| Check | Result |
| --- | --- |
| Finance onboarding | Enabled account, correct OU/title and group membership verified |
| Finance standard-user access | Created and read test file; Operations and IT denied |
| Finance policy mapping | F: mapped after targeting correction; file read verified |
| Operations transfer | Correct department, title, OU and group membership verified |
| Operations policy mapping | O: mapped, F: removed; test file created and read |
| Old and unrelated access | Finance and IT denied after transfer |
| Offboarding | Account disabled, moved to Disabled Accounts OU and departmental group removed |
| Fresh online domain sign-in | Denied |
| SMB session review | Final count 0 |
| Departmental data | Both test files retained on the server |

## What I took away

The useful part of this lab was seeing the difference between directory membership, an existing logon token, actual share access and the drives Windows displays. A GPO being listed as applied doesn't mean every preference item worked. I had to check the UNC path, user groups, preference targeting and mapped-drive state separately before deciding the problem was resolved.

This is a personal lab, not production administration. I verified the Finance and Operations mappings from the client; the IT mapping was configured but not positively tested in this exercise. The disabled-account test applies to fresh online sign-in and the checked SMB sessions, not every cached/offline or active authentication session. Production account lifecycle work would also require documented approvals, application access review, asset return, retention requirements and a broader session-revocation plan.

[Evidence index](employee-lifecycle-evidence.md) · [Simulated tickets](employee-lifecycle-tickets.md) · [Back to Home Server Lab](../README.md)
