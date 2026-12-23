# Simulated service desk requests — employee lifecycle

These are reconstructed training records for the December 2026 personal homelab. Jamie Chen is a fictional employee. The request descriptions, ticket IDs and priorities are simulated; the technical outcomes are from the actual lab.

## REQ-LAB-003 — Finance onboarding

| Field | Details |
| --- | --- |
| Category | Identity and access / new user |
| Priority | Routine (simulated) |
| Account | Jamie Chen — `jchen` |
| Requested access | Finance Assistant; Finance share |
| Status | Resolved in lab |

**Request:** Create a domain account for a new Finance employee and ensure the employee can access the Finance shared folder without access to other departments.

**Work completed:** Confirmed username availability. Created the account in the Finance OU with the correct title, department and first-logon password-change requirement. Added `GG_Finance`. Verified account properties and group membership.

**Validation:** Signed in as Jamie; Finance global and domain-local groups were present. Created and read a Finance test file. Operations and IT shares returned Access is denied. F: initially did not map even though the GPO showed as applied; direct UNC access still worked. Found the blank group SID in the preference report, reselected the group using the object picker, and refreshed user policy. F: appeared and the file read succeeded.

**Closeout:** Finance onboarding and mapping verified. No direct user ACL changes required.

[Provisioning evidence](../images/user-lifecycle-2026-12-22/03-finance-account-created.png) · [Finance mapping evidence](../images/user-lifecycle-2026-12-22/10-finance-mapped-drive-restored.png)

## REQ-LAB-004 — Department transfer

| Field | Details |
| --- | --- |
| Category | Identity and access / role change |
| Priority | Routine (simulated) |
| Account | Jamie Chen — `jchen` |
| Requested access | Operations Coordinator; remove Finance access |
| Status | Resolved in lab |

**Request:** Transfer the existing account to Operations while removing access to the former department.

**Work completed:** Updated title and department, moved the account into the Operations OU, removed `GG_Finance` and added `GG_Operations`. Verified the new direct membership and account location.

**Validation:** The first refresh retained F: and did not map O:. Existing token still showed Finance groups, although the direct Finance path was denied. Signed out and back in, checked the fresh Operations token, and refreshed policy. Only O: remained mapped. Created and read the Operations test file and confirmed Finance and IT were denied.

**Closeout:** New role access verified; former role access removed. Existing account and shared data retained.

[AD transfer verification](../images/user-lifecycle-2026-12-22/11-department-transfer-in-ad.png) · [Final drive inventory](../images/user-lifecycle-2026-12-22/16-only-operations-drive-mapped.png)

## REQ-LAB-005 — Employee offboarding

| Field | Details |
| --- | --- |
| Category | Identity and access / account disablement |
| Priority | Time-sensitive (simulated) |
| Account | Jamie Chen — `jchen` |
| Requested outcome | Disable domain sign-in and remove departmental access; retain business data |
| Status | Resolved within lab scope |

**Request:** Offboard the employee without deleting shared departmental files.

**Work completed:** Disabled the AD account, removed `GG_Operations`, moved the account to Disabled Accounts OU after correcting a typo in its destination path, and verified the disabled state and remaining Domain Users membership.

**Validation:** Initial SMB session review showed one session and zero opens. Signed the user out and verified a fresh online domain sign-in was rejected. Rechecked SMB sessions and recorded a final count of 0. Both Finance and Operations test files were present on the server.

**Closeout:** Account retained in disabled state; required test files preserved. No forced SMB session termination was needed. Other applications, offline sign-in and production retention policies were outside the lab's scope.

[Disabled-account evidence](../images/user-lifecycle-2026-12-22/17-disabled-account-and-session-review.png) · [Blocked sign-in](../images/user-lifecycle-2026-12-22/18-disabled-sign-in-rejected.png) · [Final session and data check](../images/user-lifecycle-2026-12-22/19-final-session-and-data-check.png)

[Technical case study](employee-lifecycle-management.md) · [All evidence](employee-lifecycle-evidence.md) · [Back to Home Server Lab](../README.md)
