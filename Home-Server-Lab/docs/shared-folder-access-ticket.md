# Simulated service desk ticket — Finance shared folder access

> Training record for a guided homelab simulation. Not a real service desk ticket or production incident.

| Field | Details |
| --- | --- |
| Ticket | INC-LAB-002 |
| Date | December 16–17, 2026 |
| Category | Access management / shared folders |
| Priority | P3 (simulated single-user impact) |
| Reported by | Alex Morgan (fictional Finance test account, amorgan) |
| Affected device | WIN11-CLIENT (VM 103) |
| Resource | `\\DC-01\Finance` |
| Status | Resolved in lab |

## Reported issue

The Finance user receives Access is denied when attempting to open the departmental share.

## Investigation and action

- Established working domain connectivity and expected departmental group nesting in the preceding file-services lab.
- Reproduced the failure by deliberately removing the test user's membership in `GG_Finance`, then verified that Finance access was denied.
- Restored the expected membership in `GG_Finance` on DC-01. The group was already nested in `DL_Finance_RW`.
- Finance became accessible, but the existing client token did not yet contain the Finance groups. Signed out and signed back in; the new token contained both expected groups.
- Confirmed Finance file creation, write, read, modification and deletion. Confirmed Operations and IT shares remained denied.

## Resolution note

Restored the approved lab group membership. The user could access the Finance share again and complete file operations. No password reset or direct permission grant was required. Temporary test files were removed and the departmental shares retained.

## Follow-up

No further action for the simulated user. In a real environment, document the access owner/approval and investigate why the membership changed if the removal had not been intentional.

[Technical incident](shared-folder-access-incident.md) · [Evidence](file-services-evidence.md) · [Back to Home Server Lab](../README.md)
