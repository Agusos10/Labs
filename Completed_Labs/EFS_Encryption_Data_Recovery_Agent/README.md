# EFS File Encryption and Data Recovery Agent (DRA)

![Windows Server](https://img.shields.io/badge/Windows_Server_2019-0078D6?style=for-the-badge&logo=windows&logoColor=white)
**EFS / NTFS** · **cipher** · **Local Security Policy**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Protected individual files with Windows EFS and proved that a pre-configured Data Recovery Agent can restore access after a user loses their EFS key, while a password reset cannot.

## Environment
| Host | OS | Notes |
|------|----|-------|
| PC10 | Windows Server 2019 | Removed from the domain to a stand-alone system for this lab |

| Account | Role |
|---------|------|
| Admin (local) | EFS Data Recovery Agent |
| Pat (local) | File owner / encryptor |

## Execution Methodology

### Phase 1: Prepare the host and the DRA
```powershell
Remove-Computer -UnjoinDomainCredential Administrator -Restart -Force
```
> The DRA key-removal step only works on a stand-alone machine, so PC10 is unjoined first.
- Created an EFS DRA certificate (`cipher /r`), producing `EFSRA.CER` (public) and `EFSRA.PFX` (password-protected private key) in `C:\certificates`.
- Added the DRA certificate to **Local Security Policy** (Public Key Policies → EFS).
- Created local user **Pat**.

### Phase 2: Encrypt files (GUI and CLI)
As Pat, created `C:\SecReports\{Jan,Feb,Mar}-Security.txt`, then:
```cmd
cipher /e Feb-Security.txt Mar-Security.txt   :: encrypt via CLI
cipher                                        :: show E/U status
cipher /d Mar-Security.txt                     :: decrypt one back
```
- Encrypted `Jan-Security.txt` via File Explorer; enabled color-coding so encrypted files show green.
- As Admin, confirmed the EFS files could **not** be opened (access denied), while the unencrypted `Mar` file opened fine.

### Phase 3: Break access, then recover with the DRA
- As Admin, reset Pat's password from the command line (`net user Pat Password123`). This **discards Pat's EFS private key**, so even Pat can no longer open the files.
- Imported `EFSRA.PFX`, then recovered the data as the DRA:
```cmd
cipher /d Jan-Security.txt   :: succeeds only after the DRA private key is imported
```
- Decrypted `Feb-Security.txt` via the GUI. Confirmed as Pat (new password) that all files were readable again.


## Finding (RCA)
- **Symptom:** The DRA's first `cipher /d` attempt failed even though Admin was the designated recovery agent.
- **Investigation:** `cipher` showed Admin as the recovery certificate, but the recovery **private key** was not present in the store.
- **Root Cause:** A DRA certificate in policy is not enough; the matching **private key** (`EFSRA.PFX`) has to be imported to perform recovery.
- **Fix:** Imported `EFSRA.PFX`, then recovery succeeded via both CLI and GUI.

## Enterprise Remediation
- Define the EFS DRA by GPO **before** any file is encrypted; files encrypted without a DRA are unrecoverable if the key is lost.
- Store the DRA `.PFX` private key offline with strong protection and split custody; it can decrypt any user's EFS files.
- Back up users' EFS keys (or use managed solutions like BitLocker + MBAM/Intune) so key loss does not mean data loss.
- Document DRA use in policy: it also recovers data from departed or uncooperative users during investigations.

## Lessons Learned
- An admin password reset destroys the user's EFS key by design, so a reset can never be used to read a user's encrypted files.
- EFS hides file **contents**, not the file's **name or existence**.
- Windows hides extensions by default; double-clicking `EFSRA.CER` opens the viewer, while `EFSRA.PFX` launches the import wizard.

## Skills & Technologies
EFS, File Encryption, NTFS, Data Recovery Agent, PKI, Certificates, cipher, Key Management, Symmetric & Asymmetric Encryption, Local Security Policy, Windows Server 2019, Data Protection
