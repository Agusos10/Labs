# Detective Control: Auditing File Deletions with Windows Object Access Auditing

![Windows Server](https://img.shields.io/badge/Windows_Server_2019-0078D6?style=for-the-badge&logo=windows&logoColor=white)
**Event Viewer** · **Local Security Policy** · **NTFS SACL**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Folder deletions on a Windows Server 2019 host were leaving no trace. Configured object access auditing so every deletion produces a Security log record that names the user and the object.

## Environment
| Host | OS | Account | Notes |
|------|----|---------|-------|
| PC10 | Windows Server 2019 | Jaime (LocalAdmin member) | Audit target folder: `C:\LABFILES` |

## Execution Methodology

### Phase 1: Prove the visibility gap
- Deleted `C:\LABFILES\empty`.
- Searched the **Security** log in Event Viewer for `empty`: **no results**, because deletions were not being audited.

### Phase 2: Enable the audit policy
- `secpol.msc` → Local Policies → Audit Policy → **Audit object access** → enabled **Success** and **Failure**.

### Phase 3: Configure the object-level SACL
The global switch alone does not log file activity; each object also needs an auditing entry:
- `LABFILES` → Properties → Security → Advanced → **Auditing** → Add.
- Principal: **Everyone** · Advanced permissions: **Delete** and **Delete subfolders and files**.
- Enabled **Replace all child object auditing entries** so the setting reaches every subfolder.

### Phase 4: Test the control
- Deleted `C:\LABFILES\pcaps` and reviewed the Security log:

| Event ID | Meaning | What it shows |
|----------|---------|---------------|
| **4660** | An object was deleted | Confirms a deletion, but **does not name the object** |
| **4663** | An attempt was made to access an object | `Object Name: C:\LABFILES\pcaps` plus the acting account |


## Finding (RCA)
- **Symptom:** A folder was deleted, but the Security log held no record of it.
- **Investigation:** Searched the Security log for the folder name and found nothing; checked Local Security Policy and found object access auditing off.
- **Root Cause:** Windows Server 2019 does not audit object access by default, and file auditing needs **both** the audit policy and a SACL on the object.
- **Fix:** Enabled Audit object access (Success/Failure), added an Everyone/Delete SACL to `LABFILES` with inheritance to child objects, then confirmed with Event IDs 4660 and 4663.

## Enterprise Remediation
- Push the audit settings by GPO with **Advanced Audit Policy → Object Access → Audit File System**, which is more granular than the legacy category.
- Scope SACLs to sensitive data paths only; auditing Everyone/Delete on whole volumes produces a large amount of log noise.
- Forward Security logs to a SIEM and alert on 4660/4663 bursts (for example mass deletion as a ransomware or insider indicator).
- Raise the Security log size and retention so evidence is not overwritten before review.

## Lessons Learned
- Event 4660 confirms a deletion but not *what* was deleted; correlate it with the 4663 record written just before it to get the object name.
- If no record appears after the policy change, a reboot may be needed for it to take effect.

## Skills & Technologies
Windows Event Logging, Object Access Auditing, SACL, Event Viewer, Event ID 4660, Event ID 4663, Local Security Policy, Audit Policy, Windows Server 2019, Detective Controls, Log Analysis
