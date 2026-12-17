# Shared folder access incident — missing AD group membership

**Incident:** INC-LAB-002 · **Date:** December 16–17, 2026 · **Type:** controlled access-recovery exercise

[File services setup](ad-security-groups-and-file-services.md) · [Simulated ticket](shared-folder-access-ticket.md) · [Evidence](file-services-evidence.md)

## Scenario

A standard Finance test user, `AD\amorgan`, could no longer open `\\DC-01\Finance`. The user should have access through `GG_Finance` nested in `DL_Finance_RW`. This was a guided simulation: I deliberately introduced the missing membership rather than discovering an unknown production fault.

## Baseline and fault reproduction

Before changing access, the Finance group was present in the user's directory membership. I removed the user from `GG_Finance` on DC-01, verified that the membership was gone, and tested the share from a new client logon. Access was denied as expected.

```powershell
Get-ADPrincipalGroupMembership -Identity amorgan | Select-Object Name
Remove-ADGroupMember -Identity GG_Finance -Members amorgan
Get-ADPrincipalGroupMembership -Identity amorgan | Select-Object Name
```

The test had already established working DNS, domain trust and SMB connectivity. I knew the controlled change was the missing global group membership; I did not conclude from an access-denied message alone that every real incident has the same cause.

## Restore access

I restored the authorised group membership on DC-01:

```powershell
Add-ADGroupMember -Identity GG_Finance -Members amorgan
Get-ADPrincipalGroupMembership -Identity amorgan | Select-Object Name
```

The share opened after the membership was restored. However, `whoami /groups` in the existing client session still did not show the expected Finance groups. That was a useful reminder that the directory's current state, local logon token and network authentication state are not necessarily identical.

I signed out and signed in again as the Finance user, then checked:

```powershell
whoami
whoami /groups
```

Both `GG_Finance` and `DL_Finance_RW` were present in the fresh logon token. The captures do not establish exactly which network authentication or ticket-refresh behaviour allowed the share to open before the local token refreshed.

## Verify the resolution

From the Finance user's session I performed create, write, read, modify and delete operations with a temporary file in the Finance share. `Test-Path` returned False after deletion. I then verified that Operations and IT were still denied while Finance remained accessible.

| Test | Captured result |
| --- | --- |
| Expected groups in fresh client token | Present |
| Finance share | Accessible |
| Finance temporary file lifecycle | Successful; deleted |
| Operations share | Access denied |
| IT share | Access denied |

No password reset, direct user ACL grant or additional server permission change was needed. The lab's two other users had been tested before the fault; I did not rerun their entire test matrices during this incident.

## Closeout and learning

I left the restored Finance membership in place, removed remaining test files, and verified that the three departmental shares still existed.

For a real ticket I would confirm the user's identity and approved entitlement, check the scope of the issue, compare membership against the expected access model, review share/NTFS permissions if needed, and obtain any necessary change approval before restoring access. If still blocked after a fresh session, I would escalate with the exact UNC path, error, membership and connectivity results.

[Ticket](shared-folder-access-ticket.md) · [Evidence](file-services-evidence.md) · [Back to Home Server Lab](../README.md)
