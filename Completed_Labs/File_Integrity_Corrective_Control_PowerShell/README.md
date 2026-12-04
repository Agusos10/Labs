# Corrective Control: Hash-Based File Integrity Self-Healing in PowerShell

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=for-the-badge&logo=windows&logoColor=white)
**Sysinternals NotMyFault** · **SHA-256**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Tested Windows' built-in corrective control for misbehaving code, then built a custom corrective control that detects unauthorized file changes with SHA-256 hashes and restores the file to its known-good state.

## Environment
| Host | OS | Tools |
|------|----|-------|
| PC10 | Windows Server 2019 | Sysinternals `notmyfault64`, Windows PowerShell |

## Execution Methodology

### Phase 1: Trigger the native corrective control
- Ran `notmyfault64` (the GUI version) → **Code overwrite** → **Crash**.
- Windows stopped all execution with a stop error (BSOD), wrote a partial memory dump, and rebooted clean, so the faulting code was no longer running.

### Phase 2: Detect tampering manually
```powershell
"This is important" | Set-Content notes.txt
Get-FileHash ./notes.txt -Algorithm SHA256 | Select-Object -ExpandProperty Hash | Set-Content ./hash.txt   # known-good baseline
echo blah >> notes.txt                                                                                  # simulated tampering
if ((Get-FileHash ./notes.txt -Algorithm SHA256).Hash -eq (Get-Content ./hash.txt)) {
    Write-Host "The file is correct."
} else {
    Write-Host "The file has changed. Corrective action should be initiated."
}
```

### Phase 3: Automate the control
`calchash.ps1` records the trusted baseline:
```powershell
Get-FileHash ./notes.txt -Algorithm SHA256 | Select-Object -ExpandProperty Hash | Set-Content ./hash.txt
```
`check.ps1` detects and corrects:
```powershell
if ((Get-FileHash ./notes.txt -Algorithm SHA256).Hash -ne (Get-Content ./hash.txt)) {
    "This is important" | Set-Content ./notes.txt
    Write-Host "The file has changed. Corrective action initiated."
} else {
    Write-Host "The file is correct. No corrective action needed."
}
```

### Phase 4: Test the control
| Step | `check.ps1` output |
|------|-------------------|
| Clean file | The file is correct. No corrective action needed. |
| After `echo blah >> notes.txt` | The file has changed. Corrective action initiated. (file restored) |


## Finding (RCA)
- **Symptom:** Running NotMyFault opened a Command Prompt that closed immediately, and no crash happened.
- **Investigation:** The Sysinternals folder holds two builds: `notmyfault64` (GUI) and `notmyfaultc64` (CLI, with a "c" in the name).
- **Root Cause:** Launching the CLI build without arguments exits right away.
- **Fix:** Launched the GUI `notmyfault64` build to trigger the stop error.

## Enterprise Remediation
- Use real File Integrity Monitoring (Windows SFC/WRP, Wazuh/OSSEC FIM, Tripwire) instead of single-file scripts.
- Store baseline hashes where an attacker cannot edit them; a `hash.txt` next to the file can be rewritten together with it.
- Schedule integrity checks (Task Scheduler at boot or on an interval) and send alerts to the SIEM, not only to the console.
- Rerun the baseline (`calchash.ps1`) after every **approved** change, through change management, or legitimate edits will be reverted.

## Lessons Learned
- Corrective controls do two things: address the unwanted state **and** return the system to a known-good condition.
- Hashing is the standard way to detect change; the same idea drives Windows SigVerif and boot-time integrity checks.
- `>>` appends while `Set-Content` replaces, which matters when a script writes baselines.

## Skills & Technologies
Corrective Controls, File Integrity Monitoring, SHA-256 Hashing, PowerShell Scripting, Get-FileHash, Sysinternals, NotMyFault, Stop Error Analysis, Windows Server, Automation, Incident Recovery
