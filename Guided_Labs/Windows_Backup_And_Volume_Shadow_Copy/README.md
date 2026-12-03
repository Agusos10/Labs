# Backup and Recovery: Windows Server Backup and Volume Shadow Copy

![Windows Server](https://img.shields.io/badge/Windows_Server_2019-0078D6?style=for-the-badge&logo=windows&logoColor=white)
**Windows Server Backup** · **VSS** · **diskpart**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Built data resilience on a Windows host: provisioned backup media, ran a Windows Server Backup, restored from it, and used Volume Shadow Copy Service (VSS) to roll a modified file back to a previous version.

## Environment
| Host | OS | Backup target |
|------|----|---------------|
| PC10 | Windows Server 2019 | Disk 1 → volume `Backup01` (F:) |

## Execution Methodology

### Phase 1: Prepare backup media and sample files
```cmd
diskpart
  select disk 1
  online disk
  attribute disk clear readonly
  create partition primary
  format fs=ntfs label="Backup01" quick
  assign letter=f
  exit
copy C:\SETUP\...\oui.txt C:\Users\Jaime\Documents\document0{1,2,3}.txt
copy C:\SETUP\...\oui.txt C:\Users\Public\document04.txt
```

### Phase 2: Back up with Windows Server Backup
- Windows Server Backup → **Backup Once** → Custom → added `C:\Users` → destination `Backup01 (F:)` → Backup.

### Phase 3: Volume Shadow Copy (previous versions)
```cmd
:: Disk Management -> C: Properties -> Shadow Copies -> Enable
wmic shadowcopy call create Volume=c:    :: force an immediate shadow copy
```
- Edited `C:\Users\Public\document04.txt` (added first line `changed`).
- Right-click file → **Restore previous versions** → selected the pre-edit version → Restore. Confirmed the first line was no longer `changed`.


## Finding (RCA)
- **Symptom:** VSS did not reliably hold a previous version when relying on its automatic behavior.
- **Investigation:** Default VSS is meant to snapshot on change but was not dependable in this environment.
- **Root Cause:** Automatic shadow copies are scheduled/opportunistic, not guaranteed at the moment of every edit.
- **Fix:** Forced a shadow copy with `wmic shadowcopy call create Volume=c:` before modifying the file, ensuring a restore point existed.

## Enterprise Remediation
- Use **scheduled** backups (Backup Schedule), not one-time jobs, and follow 3-2-1 (3 copies, 2 media, 1 offsite/offline).
- Treat VSS as **versioning, not backup**: it cannot restore a file that was deleted from the volume, and shadow copies live on the same disk.
- Keep at least one backup copy offline/immutable to survive ransomware, which targets reachable backups and shadow copies.
- Test restores regularly; an untested backup is an assumption, not a recovery plan.

## Lessons Learned
- VSS restores *previous versions* of existing files; deletion requires an actual backup (or File History) to recover.
- Forcing a shadow copy guarantees a known restore point rather than hoping the automatic one fired.

## Skills & Technologies
Backup and Recovery, Windows Server Backup, Volume Shadow Copy Service, VSS, diskpart, NTFS, Disaster Recovery, Data Resilience, 3-2-1 Backup, Ransomware Resilience, Windows Server 2019
