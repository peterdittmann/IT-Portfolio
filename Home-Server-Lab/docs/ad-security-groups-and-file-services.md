# Active Directory security groups and departmental file services

**Completed:** December 16–17, 2026 · **Environment:** guided personal homelab

I wanted to practise how a help desk technician might handle departmental file access rather than granting permissions directly to individual users. I built three departmental shares, tested access as standard domain users, then simulated a missing group membership and restored access.

[Access incident](shared-folder-access-incident.md) · [Simulated ticket](shared-folder-access-ticket.md) · [Screenshot evidence](file-services-evidence.md)

## Environment

| Component | Configuration |
| --- | --- |
| Proxmox | VM 102 (DC-01) and VM 103 (WIN11-CLIENT), live bridge vmbr0 |
| Domain controller | Windows Server 2022, AD DS, DNS and SMB file services |
| Domain | `ad.seasonandsavour.com` (NetBIOS: `AD`) |
| DC-01 IPv4 | `192.168.1.12` |
| Client | Windows 11 Pro, domain joined, DHCP, AD DNS |
| Share root | `C:\LabShares` on DC-01 |

This is a small lab, so the domain controller also hosts the file shares. In a business environment I would normally use a separate member file server and follow approved access requests and change procedures. No production data or real employee accounts were used.

## 1. Organise users and groups

The existing Lab OU contained Staff, Workstations, Security Groups and Disabled Accounts. I created Finance, Operations and IT under Staff, moved the existing Alex Morgan test account into Finance, and provisioned two additional standard test accounts.

| Department | Lab user | Global security group | Domain-local security group |
| --- | --- | --- | --- |
| Finance | Alex Morgan (`amorgan`) | `GG_Finance` | `DL_Finance_RW` |
| Operations | Jordan Banner (`jbanner`) | `GG_Operations` | `DL_Operations_RW` |
| IT | Taylor Higgins (`thiggins`) | `GG_IT` | `DL_IT_RW` |

I used the AGDLP pattern: accounts belong to global groups, global groups belong to domain-local groups, and the domain-local groups receive resource permissions. GG stands for global group; DL stands for domain-local group; RW indicates intended read/write access.

```mermaid
flowchart LR
    A[amorgan] --> G[GG_Finance]
    G --> D[DL_Finance_RW]
    D --> S[Finance share: Change]
    D --> N[Finance folder: Modify]
```

The same structure applies to Operations and IT. The IT test user is a standard user; departmental IT membership does not grant administrative rights.

I initially missed Apply while nesting a group in Active Directory Users and Computers. After correcting the membership, I verified the nested groups and recursive member results instead of assuming the GUI change had saved.

Example verification commands:

```powershell
Get-ADGroup -Identity GG_Finance -Properties GroupScope,GroupCategory
Get-ADGroupMember -Identity DL_Finance_RW
Get-ADGroupMember -Identity DL_Finance_RW -Recursive
Get-ADPrincipalGroupMembership -Identity amorgan | Select-Object Name
```

## 2. Configure folder permissions

The File Server role service (FS-FileServer) was available on DC-01. I created Finance, Operations and IT directories beneath `C:\LabShares`. The child folders initially inherited broad permissions. I disabled inheritance on each departmental directory, converting inherited entries to explicit entries before removing the broad Users and CREATOR OWNER entries.

For Finance I used the Advanced Security GUI; for Operations and IT I used `icacls`. The required configuration for each departmental folder was:

| Principal | NTFS permission |
| --- | --- |
| NT AUTHORITY\SYSTEM | Full control |
| BUILTIN\Administrators | Full control |
| Matching AD domain-local RW group | Modify |

The entries apply to the folder, subfolders and files. Other departmental groups have no grant. Example commands for Operations (IT uses its corresponding path and group):

```powershell
icacls "C:\LabShares\Operations" /inheritance:d
icacls "C:\LabShares\Operations" /remove "BUILTIN\Users" "CREATOR OWNER"
icacls "C:\LabShares\Operations" /grant:r "AD\DL_Operations_RW:(OI)(CI)(M)"
icacls "C:\LabShares\Operations"
(Get-Acl "C:\LabShares\Operations").AreAccessRulesProtected
```

`(OI)(CI)` makes the grant inheritable by files and subfolders; `(M)` is Modify. I checked each directory with `icacls` and `Get-Acl` to confirm the ACLs and disabled inheritance.

## 3. Configure SMB shares

I created Finance, Operations and IT shares using the matching domain-local group with Change access and BUILTIN\Administrators with Full access. For example:

```powershell
New-SmbShare -Name "Finance" -Path "C:\LabShares\Finance" `
  -FullAccess "BUILTIN\Administrators" `
  -ChangeAccess "AD\DL_Finance_RW"

Get-SmbShareAccess -Name Finance,Operations,IT
```

A principal-name error occurred while creating a share; correcting the account separator to a backslash resolved it. I also corrected the verification command to use `Get-SmbShareAccess` rather than just listing shares.

| UNC path | Share access for department | NTFS access for department |
| --- | --- | --- |
| `\\DC-01\Finance` | Change | Modify |
| `\\DC-01\Operations` | Change | Modify |
| `\\DC-01\IT` | Change | Modify |

Both SMB and NTFS permissions apply to network file access. I used matching permissions rather than broad share grants or explicit deny rules. Existing administrative, SYSVOL and NETLOGON shares were outside this exercise.

## 4. Validate access from Windows 11

Before testing as standard users, I checked name resolution, domain secure channel and TCP port 445 connectivity to DC-01. The secure channel returned True and the TCP test succeeded. I signed in as each user and used `whoami /groups` to confirm expected group membership.

| User | Finance | Operations | IT |
| --- | --- | --- | --- |
| amorgan | Allowed; create, read, update and delete verified after recovery | Denied after recovery | Denied after recovery |
| jbanner | Denied | Allowed; test file created | Denied |
| thiggins | Denied | Denied | Allowed; test file created |

The results show departmental isolation during the lab. The Finance user's full file-operation test was captured after the access-recovery exercise; the Operations and IT captures show a successful file creation rather than every possible modification operation.

## 5. Simulate and recover an access incident

I intentionally removed the Finance user's global group membership, confirmed the resulting access failure, restored membership, refreshed the user's logon session and tested file operations again. I did not need to reset the password or grant the individual direct permissions.

See the [incident notes](shared-folder-access-incident.md) and [ticket](shared-folder-access-ticket.md) for the sequence.

## 6. Closeout

I removed the lab test files from the departmental shares and verified the three directories and SMB shares remained. The departmental OUs, groups and permissions were left configured for further labs.

The setup ACLs and all three departmental SMB access entries were validated before the incident. I did not capture a second full ACL enumeration after recovery or repeat every user's regression test at that point. The final Finance access and isolation tests and share inventory confirm the observed recovery, not a comprehensive production permissions audit.

Next: user offboarding, custom Group Policy and additional permissions regression testing.

[Evidence index](file-services-evidence.md) · [Back to Home Server Lab](../README.md)
