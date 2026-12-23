# User offboarding checklist — Windows domain

This is a reusable support procedure based on my fictional employee offboarding exercise. Production steps must follow the employer's authorisation, retention, security and incident-handling policies; I did not perform these broader production processes in my lab.

## Before making changes

- [ ] Verify the request, account identity, effective time and authorised requester.
- [ ] Confirm any legal hold or retention obligations and who owns the employee's data. Do not delete accounts or data without documented authorisation.
- [ ] Review access groups, assigned devices, applications, active sessions and other accounts in scope.
- [ ] Record the starting state and requested outcome.

## Disable and remove access

- [ ] Disable the AD account.
- [ ] Remove departmental and other non-required access memberships as approved.
- [ ] Move the account to the designated Disabled Accounts OU, if that is the organisation's procedure.
- [ ] Confirm the account is disabled and review remaining group memberships.
- [ ] Review open files and SMB sessions; coordinate session termination if required and authorised. Avoid disrupting unrelated users or unsaved work.
- [ ] Follow the approved process for application, VPN, remote access, cloud and other session or credential revocation when applicable.
- [ ] Arrange asset return and handover of business data through the designated teams.

## Validate and close

- [ ] Confirm the disabled account is rejected during a fresh online domain sign-in test (using authorised lab credentials or an approved verification method).
- [ ] Recheck active sessions against the expected outcome; escalate remaining access.
- [ ] Confirm required data is preserved and accessible by its authorised owner or administrator.
- [ ] Record what was verified and what remains outside scope; close or escalate with evidence.

## Lab example

Jamie Chen (`jchen`) was disabled, removed from `GG_Operations` and moved to Lab > Disabled Accounts. Only Domain Users remained in the direct membership query. A fresh Windows sign-in was denied, the final matching SMB session count was 0, and both prior departmental test files remained on the server.

The lab did not test offline cached sign-in or every other authentication/session type.

[Offboarding ticket](employee-lifecycle-tickets.md#req-lab-005--employee-offboarding) · [Screenshot evidence](employee-lifecycle-evidence.md)
