# Active Directory Group Policy: OUs, GPOs, and Logon Scripts

![Windows Server](https://img.shields.io/badge/Windows_Server_2019-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-0078D6?style=for-the-badge&logo=microsoft&logoColor=white)
**Group Policy Management** · **gpresult / RSoP**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Used Active Directory Group Policy to enforce security configuration on a sales division: built an OU, linked a GPO, pushed an account-lockout policy and a managed folder, verified application, and deployed logon/logoff scripts.

## Environment
| Host | OS | Role |
|------|----|------|
| DC10 | Windows Server 2019 | Domain controller (ad.structureality.com) |
| PC10 | Windows Server 2019 | Domain client (GPO target) |

## Execution Methodology

### Phase 1: Build the OU and link a GPO
- AD Users and Computers → created OU **SalesClients**; **moved** existing objects Dani (user), Cam (admin) and PC10 (computer) into it.
- Group Policy Management → created and linked GPO **SalesPolicy** to SalesClients.
- Settings in the GPO:
  - **Computer Config** → Account Lockout Policy → **Account lockout threshold = 3**.
  - **User Config** → Preferences → Folders → **Create `C:\SalesDocs`**.

### Phase 2: Verify application
```cmd
gpresult /r   :: as Dani: USER SETTINGS show SalesPolicy; no COMPUTER section (non-admin)
gpresult /r   :: as Cam (elevated): both COMPUTER and USER settings shown
rsop.msc      :: Account Lockout Policy -> Source GPO = SalesPolicy
```
Confirmed `C:\SalesDocs` was created on PC10 after reboot.

### Phase 3: Create and deploy logon/logoff scripts
- Shared `C:\scripts` (Everyone Full Control) on DC10; created `logon.txt` / `logoff.txt`, wrapped by `.cmd` launchers:
```cmd
echo \\DC10\scripts\logon.txt  > c:\scripts\scriptlogon.cmd
echo \\DC10\scripts\logoff.txt > c:\scripts\scriptlogoff.cmd
```
- GPO → User Config → Windows Settings → **Scripts (Logon/Logoff)** → added `\\DC10\scripts\scriptlogon.cmd` and `scriptlogoff.cmd` (UNC paths).
- Enabled "Display instructions in logoff scripts as they run."
- Rebooted PC10, signed in as Dani: logon script displayed; sign-out ran the logoff script.


## Finding (RCA)
- **Symptom:** As Dani, `gpresult /r` showed only USER SETTINGS, no COMPUTER SETTINGS.
- **Investigation:** Re-ran it as Cam in an **elevated** prompt; both sections appeared.
- **Root Cause:** Viewing computer-scope policy results requires local admin rights; a standard user only sees user-scope results.
- **Fix:** Used an administrator account with an elevated Command Prompt (and `rsop.msc`) to confirm the computer settings and their source GPO.

## Enterprise Remediation
- Structure AD into OUs by role/function and link GPOs at the OU level for least-privilege, targeted policy; avoid overloading the Default Domain Policy.
- Reference scripts by **UNC path** (`\\DC10\scripts\...`), not local paths, so they work regardless of which host the user signs in to.
- Validate every GPO change with `gpresult`/RSoP before and after; precedence and inheritance can produce unexpected results.
- Secure the scripts share (least privilege, not Everyone Full Control in production) since logon scripts run automatically.
- Reboot or `gpupdate /force` to apply computer-scope changes reliably.

## Lessons Learned
- Group Policy centralizes security configuration and automation across the domain, which is faster and more consistent than per-host changes.
- gpresult/RSoP are the tools to prove a GPO actually applied and to see which GPO won.

## Skills & Technologies
Active Directory, Group Policy, GPO, Organizational Units, Account Lockout Policy, Group Policy Preferences, Logon/Logoff Scripts, gpresult, RSoP, UNC Paths, Automation, Centralized Management, Windows Server 2019
