# Employee lifecycle — screenshot evidence

Selected screenshots from my December 2026 personal Windows domain lab. They show the commands and outcomes from onboarding, Group Policy troubleshooting, transfer and offboarding. Screenshots are cropped to guest windows and flattened to PNG; opaque masks cover selected domain/IP details, security identifiers, session IDs and temporary password entry indicators. No commands or results were reconstructed.

[Case study](employee-lifecycle-management.md) · [Simulated tickets](employee-lifecycle-tickets.md) · [Onboarding checklist](employee-onboarding-checklist.md) · [Offboarding checklist](employee-offboarding-checklist.md)

## Key results

**Finance onboarding:** successful policy refresh, Finance drive F: and a verified read.

![Finance mapped drive and successful test file read](../images/user-lifecycle-2026-12-22/10-finance-mapped-drive-restored.png)

**Department transfer:** only Operations O: remains mapped.

![Operations drive mapped after the transfer](../images/user-lifecycle-2026-12-22/16-only-operations-drive-mapped.png)

**Offboarding:** a fresh sign-in attempt is rejected.

![Windows sign-in rejected for disabled account](../images/user-lifecycle-2026-12-22/18-disabled-sign-in-rejected.png)

## Full evidence index

### Environment and onboarding

| Screenshot | What it shows |
| --- | --- |
| [01-share-inventory-and-nesting](../images/user-lifecycle-2026-12-22/01-share-inventory-and-nesting.png) | Baseline shares and Operations group nesting. Operations SMB rights are Change for its resource group and Full for administrators. |
| [02-client-connectivity](../images/user-lifecycle-2026-12-22/02-client-connectivity.png) | Domain secure channel, DC name resolution and TCP 445 reachability all succeed. |
| [03-finance-account-created](../images/user-lifecycle-2026-12-22/03-finance-account-created.png) | Jamie Chen provisioned in Finance; enabled, Finance Assistant, pwdLastSet 0 and direct Finance membership. |
| [04-finance-access-validation](../images/user-lifecycle-2026-12-22/04-finance-access-validation.png) | Finance group token; created and read a Finance file; Operations and IT access denied. |

### Group Policy configuration and troubleshooting

| Screenshot | What it shows |
| --- | --- |
| [05-department-drive-map-configuration](../images/user-lifecycle-2026-12-22/05-department-drive-map-configuration.png) | Group Policy Preferences lists F:, I: and O: with Replace actions. Finance item shows removal when no longer applied and direct filtering. |
| [06-gpo-staff-ou-link](../images/user-lifecycle-2026-12-22/06-gpo-staff-ou-link.png) | Drive-map GPO linked and enabled at Staff OU, Authenticated Users security filtering, no WMI filter. |
| [07-gpo-applied-but-drive-missing](../images/user-lifecycle-2026-12-22/07-gpo-applied-but-drive-missing.png) | Policy listed in applied GPOs and Finance groups present; net use empty, F: unavailable. |
| [08-direct-unc-still-works](../images/user-lifecycle-2026-12-22/08-direct-unc-still-works.png) | Although F: is absent, a direct UNC read succeeds; the Application log query returns no matching Drive Maps events. |
| [09-targeting-sid-missing](../images/user-lifecycle-2026-12-22/09-targeting-sid-missing.png) | Finance preference report: F: location, Replace, removal when no longer applied, group name present but SID field blank before correction. |
| [10-finance-mapped-drive-restored](../images/user-lifecycle-2026-12-22/10-finance-mapped-drive-restored.png) | Successful user policy refresh; net use shows F: and the previously created Finance file reads successfully. |

### Department transfer

| Screenshot | What it shows |
| --- | --- |
| [11-department-transfer-in-ad](../images/user-lifecycle-2026-12-22/11-department-transfer-in-ad.png) | Department and title changed to Operations; account moved to Operations OU; Finance direct membership replaced with Operations. |
| [12-stale-mapping-after-transfer](../images/user-lifecycle-2026-12-22/12-stale-mapping-after-transfer.png) | After a user policy refresh, F: remained and O: was unavailable. |
| [13-old-token-new-share-access](../images/user-lifecycle-2026-12-22/13-old-token-new-share-access.png) | Old Finance groups still appear locally, but direct Finance read is denied and Operations listing returns without an error. |
| [14-new-operations-token](../images/user-lifecycle-2026-12-22/14-new-operations-token.png) | After a fresh sign-in, the corrected whoami /groups command shows Operations global and domain-local groups. |
| [15-operations-access-and-restrictions](../images/user-lifecycle-2026-12-22/15-operations-access-and-restrictions.png) | Operations test file exists on O: and reads successfully; Finance file and IT share are denied. |
| [16-only-operations-drive-mapped](../images/user-lifecycle-2026-12-22/16-only-operations-drive-mapped.png) | net use lists only O: mapped to Operations; Finance mapping is absent. |

### Offboarding and closeout

| Screenshot | What it shows |
| --- | --- |
| [17-disabled-account-and-session-review](../images/user-lifecycle-2026-12-22/17-disabled-account-and-session-review.png) | Account disabled, moved to Disabled Accounts OU, Domain Users only; one existing SMB session with zero opens at initial check. |
| [18-disabled-sign-in-rejected](../images/user-lifecycle-2026-12-22/18-disabled-sign-in-rejected.png) | Windows 11 refuses Jamie Chen sign-in because the account has been disabled. |
| [19-final-session-and-data-check](../images/user-lifecycle-2026-12-22/19-final-session-and-data-check.png) | Final SMB session count 0; corrected Get-Item output confirms both departmental test files remain. |

## Evidence boundaries

- The account was created with a first-logon password-change requirement; the actual password change was not separately captured.
- The pre-fix report shows a blank targeting SID. The corrected targeting was confirmed during the exercise, and the successful Finance and Operations mapping results are captured. There is no separate post-fix screenshot of every populated SID.
- IT mapping was configured, but a successful IT-user mapping was not tested in this exercise.
- The final sign-in denial and zero SMB sessions are verified. This is not evidence of immediate revocation of all existing sessions or offline cached logons.
- The two test files remained on the server. No claim is made about formal production retention, backup restoration, or company-wide offboarding.

Some expected Access is denied outputs and corrected command errors are retained intentionally.

[Back to Home Server Lab](../README.md)
