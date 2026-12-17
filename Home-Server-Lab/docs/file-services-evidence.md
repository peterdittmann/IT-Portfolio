# Departmental file services — screenshot evidence

These are selected screenshots from my guided December 16–17, 2026 homelab. The original screenshots were cropped to the guest console and exported as flattened PNGs; domain-specific security identifiers and the global IPv6 address were covered with opaque masks. The relevant commands, errors, group names, test identities, private lab addresses and results remain visible. No screenshot content was reconstructed.

[Lab setup](ad-security-groups-and-file-services.md) · [Incident](shared-folder-access-incident.md) · [Simulated ticket](shared-folder-access-ticket.md)

## Key results

**Folder permissions:** final ACLs and inheritance checks for all three departmental folders.

![Verified Finance, Operations and IT ACLs](../images/file-services-2026-12-17/10-all-department-ntfs-acls.png)

**Access recovery:** the Finance user performs file operations and confirms the temporary file was deleted.

![Finance file operations after recovery](../images/file-services-2026-12-17/29-incident-file-operations.png)

**Least privilege:** Finance remains accessible while IT and Operations return Access is denied.

![Finance isolation after recovery](../images/file-services-2026-12-17/30-incident-least-privilege.png)

## Full evidence index

Open any screenshot for the original-resolution guest console crop.

### Directory and permissions configuration

| Screenshot | What it shows |
| --- | --- |
| [01-ad-environment-baseline](../images/file-services-2026-12-17/01-ad-environment-baseline.png) | Existing domain, OUs, accounts and volumes. |
| [02-departmental-ou-structure](../images/file-services-2026-12-17/02-departmental-ou-structure.png) | Finance, Operations and IT beneath the Staff OU. |
| [03-security-group-scopes](../images/file-services-2026-12-17/03-security-group-scopes.png) | Six security groups: three Global and three DomainLocal. |
| [04-security-group-nesting](../images/file-services-2026-12-17/04-security-group-nesting.png) | Global groups nested in the corresponding domain-local groups; corrected command typo remains visible. |
| [05-user-provisioning](../images/file-services-2026-12-17/05-user-provisioning.png) | Three enabled lab users in departmental OUs, with global group assignment commands. |
| [06-recursive-group-membership](../images/file-services-2026-12-17/06-recursive-group-membership.png) | Recursive membership of each domain-local group returns the matching lab user. |
| [07-file-server-baseline](../images/file-services-2026-12-17/07-file-server-baseline.png) | File Server role installed, existing share inventory and initial authorization membership checks. |
| [08-inherited-ntfs-acl](../images/file-services-2026-12-17/08-inherited-ntfs-acl.png) | New directories and original inherited Finance ACL with broad Users and CREATOR OWNER entries. |
| [09-finance-ntfs-acl](../images/file-services-2026-12-17/09-finance-ntfs-acl.png) | Finance explicit ACL and protected inheritance; SYSTEM and Administrators Full, Finance RW group Modify. |
| [10-all-department-ntfs-acls](../images/file-services-2026-12-17/10-all-department-ntfs-acls.png) | IT ACL commands, all three final folder ACLs, and AreAccessRulesProtected True for each. |
| [11-smb-share-permissions](../images/file-services-2026-12-17/11-smb-share-permissions.png) | Share creation, three UNC share mappings and six expected Get-SmbShareAccess entries. |
| [12-client-connectivity](../images/file-services-2026-12-17/12-client-connectivity.png) | Secure channel True, DNS A/AAAA resolution and TCP 445 success; global IPv6 address masked. |

### Standard-user access tests

| Screenshot | What it shows |
| --- | --- |
| [13-finance-user-token](../images/file-services-2026-12-17/13-finance-user-token.png) | Initial Finance user token includes both departmental groups; domain-specific SIDs masked. |
| [14-operations-user-token](../images/file-services-2026-12-17/14-operations-user-token.png) | Operations user has GG_Operations and DL_Operations_RW; domain-specific SIDs masked. |
| [15-operations-authorized-access](../images/file-services-2026-12-17/15-operations-authorized-access.png) | Operations user opens Operations and creates a test text document. |
| [16-operations-finance-denied](../images/file-services-2026-12-17/16-operations-finance-denied.png) | Operations user denied Finance access. |
| [17-operations-it-denied](../images/file-services-2026-12-17/17-operations-it-denied.png) | Operations user denied IT access. |
| [18-it-user-token](../images/file-services-2026-12-17/18-it-user-token.png) | IT user has GG_IT and DL_IT_RW; domain-specific SIDs masked. |
| [19-it-authorized-access](../images/file-services-2026-12-17/19-it-authorized-access.png) | IT user opens IT and creates a test text document. |
| [20-it-operations-denied](../images/file-services-2026-12-17/20-it-operations-denied.png) | IT user denied Operations access. |
| [21-it-finance-denied](../images/file-services-2026-12-17/21-it-finance-denied.png) | IT user denied Finance access. |

### Controlled access incident and closeout

| Screenshot | What it shows |
| --- | --- |
| [22-incident-membership-baseline](../images/file-services-2026-12-17/22-incident-membership-baseline.png) | Finance membership present before deliberate fault. |
| [23-incident-membership-removed](../images/file-services-2026-12-17/23-incident-membership-removed.png) | Finance global group membership intentionally removed; only Domain Users returned by direct membership query. |
| [24-incident-finance-denied](../images/file-services-2026-12-17/24-incident-finance-denied.png) | Finance share access denied after membership removal. |
| [25-incident-membership-restored](../images/file-services-2026-12-17/25-incident-membership-restored.png) | Finance membership added back and verified on DC-01. |
| [26-incident-finance-access-restored](../images/file-services-2026-12-17/26-incident-finance-access-restored.png) | Finance share opens successfully; empty directory shown. |
| [27-incident-stale-client-token](../images/file-services-2026-12-17/27-incident-stale-client-token.png) | Existing Finance session still lacks GG/DL entries in filtered token output. |
| [28-incident-fresh-client-token](../images/file-services-2026-12-17/28-incident-fresh-client-token.png) | Fresh sign-in shows both Finance groups; domain-specific SIDs masked. |
| [29-incident-file-operations](../images/file-services-2026-12-17/29-incident-file-operations.png) | Finance create, write, read, append, reread and delete; Test-Path False; domain-specific SIDs masked. |
| [30-incident-least-privilege](../images/file-services-2026-12-17/30-incident-least-privilege.png) | Finance accessible, IT and Operations denied; domain-specific SIDs masked. |
| [31-final-cleanup-and-share-inventory](../images/file-services-2026-12-17/31-final-cleanup-and-share-inventory.png) | Two remaining test files removed, directories retained, all three shares confirmed after correcting a spelling error. |

## Evidence boundaries

The initial Finance group token was captured, but separate screenshots of every initial Finance file-access test were not supplied. Its full file-operation and cross-department denial evidence is from after recovery. Operations and IT evidence documents file creation and cross-department denial, not a complete file lifecycle test. The final share inventory does not substitute for a fresh ACL audit.

The screenshots show a controlled lab exercise. Some corrected command errors and expected access-denied outputs are intentionally retained to document the troubleshooting process.

[Back to Home Server Lab](../README.md)
