# Windows IT Support Lab

I created five simulated end-user problems in a Windows 10 VM to practise investigating and resolving common support requests. These were controlled exercises, not customer tickets or paid IT experience.

## Environment

Ubuntu host, QEMU/KVM with virt-manager, Windows 10 VM (`Win10`), administrator and standard local user accounts.

![Local user accounts used in the exercises](screenshots/User_Accounts.png)

*Local user accounts used in the exercises*

## 1. Password reset

A simulated user could not sign in because the correct password was unavailable. I confirmed the account existed and Windows was operational, reset the password using administrator privileges, then successfully signed in with the updated credentials. In a workplace I would verify identity and follow the approved reset procedure first.

![Password reset — lab evidence](screenshots/Password_Reset.png)

*Password reset — lab evidence*

## 2. Folder access denied

I checked the folder security settings and found that the affected account lacked the required access. I adjusted the permissions and confirmed the folder opened under that account.

![Folder access denied — lab evidence](screenshots/Folder_Permissions.png)

*Folder access denied — lab evidence*

## 3. Shared folder access

I reviewed both share and NTFS permissions. Neither provided the required access in this scenario. I adjusted both and retested access as the affected user.

![Shared folder access — lab evidence](screenshots/Shared_Folder.png)

*Shared folder access — lab evidence*

## 4. Print queue

I investigated stuck print jobs, checked the Windows printing services, cleared the affected queue and restarted Print Spooler. The original lab notes record successful print-job processing afterwards; physical printer output was not documented.

![Print queue — lab evidence](screenshots/Print_Spooler.png)

*Print queue — lab evidence*

## 5. Slow startup

I reviewed startup applications in Task Manager, disabled non-essential entries and restarted the VM. I observed improved startup performance, but did not record a timed benchmark.

![Slow startup — lab evidence](screenshots/Startup_Performance.png)

*Slow startup — lab evidence*

## What I learned

A change made as an administrator is not proof that a user's problem is fixed. Retesting with the affected account matters, particularly for permissions. Shared resource access can depend on both share and NTFS permissions.

For more diagnostic exercises, see the [Troubleshooting Playbook](../Troubleshooting-Playbook/README.md). For domain account support, see my later [AD lockout case](../Home-Server-Lab/docs/ad-user-provisioning-and-account-recovery.md).

[Back to portfolio](../README.md)
