# Simulated help desk ticket — AD account lockout

**Status:** Resolved (homelab simulation)  
**Affected user:** amorgan  
**Endpoint:** WIN11-CLIENT

**Reported issue:** Unable to sign in after repeated incorrect password attempts.

**Investigation:** Account enabled, locked out, five bad logons, password not expired. Security event 4740 identified the caller workstation.

**Resolution:** Unlocked the account using PowerShell. No password reset required.

**Validation:** LockedOut False; BadLogonCount 0; password timestamp unchanged. Client identity and new Kerberos tickets verified. Event 4767 recorded the unlock.

**Closure:** Temporary test policy removed and original domain settings verified. In production, identity verification and investigation of unexpected lockouts would be required.

[Technical case study](ad-user-provisioning-and-account-recovery.md)
