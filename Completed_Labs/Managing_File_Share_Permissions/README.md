# Managing Linux, NTFS, and Share Permissions

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server_2019-0078D6?style=for-the-badge&logo=windows&logoColor=white)
**chmod** · **icacls** · **PowerShell SMB** · **Effective Access**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Applied least-privilege access control across platforms: fixed over-permissive Linux file permissions, managed Windows NTFS permissions, read Effective Access, and set SMB share permissions.

## Environment
| Host | OS | Role |
|------|----|------|
| KALI | Kali Linux | Linux permissions (`chmod`) |
| PC10 | Windows Server 2019 | NTFS (`icacls`) and SMB share permissions |

## Execution Methodology

### Phase 1: Linux permissions (symbolic and octal)
```bash
chmod u+x testfile.txt           # symbolic edits
chmod go-r,u-x testfile.txt
chmod 740 testfile.txt           # octal: rwx / r / ---
# Fix demofile.sh: full for owner, execute for group, none for others
chmod 710 demofile.sh            # -rwx--x---
```
`demofile.sh` was world-rwx; reset to **710** so only the owner has full access and the group can execute.

### Phase 2: Windows NTFS permissions
```powershell
cd C:\LABFILES
icacls .\comptia-logo.jpg                 # Users group had ReadAndExecute
icacls .\comptia-logo.jpg /deny dylan:R   # explicit deny read
icacls .\comptia-logo.jpg /grant dylan:F  # grant full control
icacls .\comptia-logo.jpg /remove:g dylan # remove dylan's explicit entry
```

### Phase 3: Effective Access
- File → Properties → Security → Advanced → **Effective Access** tab → selected user `dylan` → **View effective access**.
- Confirmed dylan lacked Full control / Change permissions / Take ownership (not a Power Users member). Effective Access is predictive only; it changes nothing.

### Phase 4: SMB share permissions
```powershell
New-SmbShare -Name "LABFILES" -Path "C:\LABFILES" -Description "Share for LABFILES"
Get-SmbShare
Get-SmbShareAccess -Name "LABFILES"
Grant-SmbShareAccess -Name "LABFILES" -AccountName "dylan" -AccessRight Change
Revoke-SmbShareAccess -Name "LABFILES" -AccountName "dylan"
```


## Finding (RCA)
- **Symptom:** Removing dylan's explicit NTFS entry did not necessarily remove dylan's access.
- **Investigation:** Checked group memberships; dylan still inherited permissions from groups with access to the object.
- **Root Cause:** Removing a user-specific ACE only drops customizations; inherited group permissions remain.
- **Fix:** Used **Effective Access** to see the accumulated result of direct and inherited permissions, rather than assuming the object was locked down.

## Enterprise Remediation
- Assign access to **role-based groups**, not individual users; it scales and is auditable.
- Remember that network access is the **most restrictive** of share and NTFS permissions combined; keep share permissions broad and enforce at NTFS, or vice versa, but document which.
- Avoid explicit Deny except for targeted exceptions; it overrides allows and is easy to forget.
- Use Effective Access (or `icacls`) during access reviews to verify real access instead of relying on the ACL at a glance.

## Lessons Learned
- Linux octal maps RWX to 4-2-1: `710` = owner rwx (7), group x (1), others none (0).
- Windows access is cumulative across direct and inherited entries; the only reliable view is Effective Access.

## Skills & Technologies
Access Control, Least Privilege, Linux File Permissions, chmod, Octal Notation, NTFS Permissions, icacls, Effective Access, SMB Shares, PowerShell, Windows Server 2019, Kali Linux, Identity and Access Management
