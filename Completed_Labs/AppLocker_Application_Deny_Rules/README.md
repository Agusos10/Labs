# AppLocker: Blocking Applications by Path and File Hash

![Windows](https://img.shields.io/badge/Windows_Server_2019-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
**AppLocker** · **Local Security Policy**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
As a security team member at Structureality Inc., restricted which applications can run on the PC10 workstation by creating AppLocker deny rules, one based on a file path and one based on a file hash.

## Environment
| Host | OS | Role |
|------|----|------|
| PC10 | Windows Server 2019 (used as a client) | Workstation receiving the policy |

## Execution Methodology

### Phase 1: Baseline and enable enforcement
1. Opened Registry Editor to confirm it could run before any policy.
2. Started the Application Identity service, which AppLocker needs to evaluate rules:
```powershell
net start appidsvc
```
3. In `secpol.msc` > Application Control Policies > AppLocker, set all four rule collections to **Configured: Enforce rules**.

### Phase 2: Deny by path
1. Created an Executable rule: **Deny**, **Everyone**, path `%WINDIR%\regedit.exe`.
2. Applied it with `gpupdate /force`.
3. Launched Registry Editor from PowerShell and from the Start menu. Group policy blocked both.

### Phase 3: Deny by file hash
1. Created an Executable **Deny** rule using **File hash** for `firefox.exe` in `C:\Program Files\Mozilla Firefox`.
2. Ran `gpupdate /force`.
3. Launched Firefox. Windows reported the app was blocked by the system administrator.

## Path Rules vs. Hash Rules
| Rule type | Matches on | Still blocks after rename or move? | Trade-off |
|---|---|---|---|
| Path | Name and location | No | Simple, easy to bypass |
| File hash | File contents | Yes | More overhead; a new version of the file has a new hash |

## Finding (RCA): Users can run applications outside their job role
- **Symptom:** A standard workstation can launch tools such as Registry Editor that the user's duties do not require.
- **Investigation:** Confirmed Registry Editor opened before any application control policy.
- **Root Cause:** No application execution policy was enforced.
- **Fix:** Enforced AppLocker and added path and hash deny rules, then verified each block.

## Enterprise Remediation
- Prefer an allow list (default deny) over deny rules, which only stop what is already known.
- Deploy AppLocker through a domain GPO, not per-host local policy.
- Run rules in **Audit only** mode first and review the AppLocker event logs before enforcing.
- Use publisher rules for software that updates often, and hash rules for unsigned files.
- Set the Application Identity service to start automatically so enforcement survives a reboot.
- Put rule changes through change management, since a bad rule can block business software.

## Skills & Technologies
Application Control, AppLocker, Allow Listing, Deny Listing, Group Policy, Local Security Policy, Least Privilege, System Hardening, File Hashing, PowerShell, Windows Server 2019, Change Management
