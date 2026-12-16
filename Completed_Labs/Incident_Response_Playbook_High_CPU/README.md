# Incident Response Playbook: Rogue Process Consuming CPU

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
**Task Manager** · **MetaDefender** · **Samba**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment. The "rogue" process is a simulation launched from a lab script, not a real incident.

## Scenario & Objective
The SIEM reported PC10's CPU at or near 100% while the SOAR platform was offline after a failed reconfiguration and update. Worked a pre-written high-CPU playbook by hand: identify, terminate, hash, look up, attribute and quarantine the offending file.

**SOC case report:** [IR-2026-004](../../01-alert-triage-and-siem/ir-2026-004-high-cpu-playbook/README.md) covers the same lab with a hypothesis matrix, timeline and evidence gaps.

## Environment
| Host | OS | Role |
|------|----|------|
| PC10 | Windows Server 2019 (used as a client) | Affected workstation |
| KALI | Kali Linux (10.1.16.66) | Quarantine system |

## Execution Methodology
The playbook offers several methods per step. These are the ones used.

### Setup: start the simulated process
Ran `C:\LABFILES\Playbook-Lab.ps1`, then closed the console so the process did not sit under PowerShell.

### Step 1: Identify
Sorted Task Manager's details view by CPU. The top consumer was `HeavyLoad`.

### Step 2: Terminate
Right-clicked `HeavyLoad` and selected **End Task**. No instance remained.

### Step 3: Locate and hash
```powershell
cd c:; Get-ChildItem -Path "C:\" -Recurse -File -ErrorAction SilentlyContinue | Where-Object { $_.Name -eq "HeavyLoad.exe" }
Get-FileHash -Path "c:\Users\HeavyLoad.exe" -Algorithm SHA256 > c:\Users\HeavyLoad-Hash.txt
```
The file under `C:\Users` is a lab-made copy of JAM Software's HeavyLoad stress tool, installed in `C:\Program Files\JAM Software\HeavyLoad`.

### Step 4: Online hash lookup
Searched the SHA-256 on MetaDefender. The file was unknown or not known to be malware, which does not prove it is safe. Looking up a hash avoids uploading the file.

### Step 5: Determine the owner
File Explorer > Properties > Security > Advanced showed the owner as `Guest`.

### Step 6: Archive
Zipped the executable with its hash file (**Send to > Compressed folder**). Explorer could not write to `C:\Users`, so the archive was created on the desktop and moved to `C:\`.

### Step 7: Copy to quarantine
On KALI, added a Samba share and restarted the service:

```text
[quarantine]
path = /root/quarantine
browsable = yes
read only = no
guest ok = no
valid users = root
```
On PC10, then on KALI to test the archive:

```text
net use z: \\10.1.16.66\quarantine /user:root
copy HeavyLoad.zip z:\HeavyLoad.zip
net use z: /delete
unzip -t HeavyLoad.zip
```

**Not covered here:** the playbook's last two steps (remove the file, file an incident report to the SOC) are not in the recorded lab notes, so they are not claimed.

## Finding (RCA): Sustained high CPU on PC10
- **Symptom:** SIEM reported CPU at or near 100%; SOAR could not respond.
- **Investigation:** Task Manager, file search, SHA-256 hash, MetaDefender lookup and file ownership.
- **Root Cause:** The lab script launched `HeavyLoad`, a stress-testing tool, from a copy in `C:\Users` owned by `Guest`.
- **Fix:** Terminated the process and quarantined a copy of the file. Removal was not recorded.

## Enterprise Remediation
- Capture memory and process details (path, parent, command line) before terminating.
- Remove the file after the quarantine copy is verified, then confirm it does not relaunch.
- Disable the Guest account and block execution from user-writable paths with application control.
- Use a dedicated low-privilege, write-only account for quarantine shares instead of `root`, and password-protect sample archives.
- Restore the SOAR platform and test playbooks against its failure.

## Lessons Learned
- A legitimate signed-vendor tool can be the offending process. "Not known malware" and "authorized" are separate questions.
- Playbooks keep response possible when automation is down.
- Terminating first is fast but loses volatile evidence.

## Skills & Technologies
Incident Response, Incident Response Playbooks, SOAR, SIEM Alerting, Triage, Process Analysis, Task Manager, PowerShell, Get-FileHash, SHA-256, MetaDefender, Malware Triage, File Ownership Analysis, Evidence Quarantine, Samba, Kali Linux, Windows Server 2019
