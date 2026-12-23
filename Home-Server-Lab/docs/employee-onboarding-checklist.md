# User onboarding checklist — Windows domain

A reusable support procedure based on my fictional Finance onboarding in the [employee lifecycle lab](employee-lifecycle-management.md). Approval, identity verification and credential delivery steps below describe a proposed workplace workflow, not a real approval process performed in this lab.

## Before making changes

- [ ] Confirm the request is authorised by an appropriate manager or access owner, including start date, name, department and role.
- [ ] Confirm the unique username, required OU and approved role groups; check that the account does not already exist.
- [ ] Confirm domain services and workstation connectivity if needed.
- [ ] Record the request and planned access in the ticket.

## Account provisioning

- [ ] Create the account in the correct OU. Populate name, username, department and job title.
- [ ] Generate and enter a temporary password securely; require change at first logon. Do not put the password in the ticket, shell history or screenshots.
- [ ] Add only the approved global role group; use the existing domain-local permission groups, rather than assigning individual resource ACLs.
- [ ] Verify the account is enabled, properties are correct, and group membership matches the request.
- [ ] Arrange secure credential delivery through the approved channel.

## Client validation

Use the intended standard-user context, not an administrator session.

- [ ] Verify domain sign-in and user identity (`whoami`).
- [ ] Check the effective groups (`whoami /groups`).
- [ ] Refresh policy if required (`gpupdate /target:user /force`).
- [ ] Inspect applied user policy (`gpresult /r /scope:user`) and mapped drives (`net use`).
- [ ] Verify the authorised share can be accessed and a harmless test file can be created and read when authorised.
- [ ] Verify unrelated departmental shares are denied.
- [ ] If the UNC works but the mapped drive is missing, review the GPO preference, item-level targeting and actual client token.
- [ ] Record actual verification results, exceptions and any follow-up. Close or hand off the request.

## Lab example

| Field | Value |
| --- | --- |
| Test user | Jamie Chen (`jchen`) |
| Department and role | Finance — Finance Assistant |
| Role group | `GG_Finance` |
| Expected mapped drive | F: — Finance |
| Observed | Finance write/read succeeded; Operations and IT denied; F: mapped after targeting correction |

[Onboarding ticket](employee-lifecycle-tickets.md#req-lab-003--finance-onboarding) · [Screenshot evidence](employee-lifecycle-evidence.md)
