# Password Attacks and Domain Policy Hardening

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server_2019-0078D6?style=for-the-badge&logo=windows&logoColor=white)
**Hydra** · **John the Ripper** · **PowerShell / Active Directory** · **NIST SP 800-63B**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
After a wave of account breaches, demonstrated three password attacks (spraying, dictionary, brute force) to show how weak passwords fall, then hardened the domain password and lockout policy against them, informed by NIST SP 800-63B.

## Environment
| Host | OS | Role |
|------|----|------|
| KALI | Kali Linux | Attacker (Hydra, John the Ripper) |
| MS10 | Windows | Target of the attacks (10.1.16.2), `HR` share, NTLM hashes |
| DC10 | Windows Server 2019 | Domain controller (Structureality), policy hardening |

## Execution Methodology

### Phase 1: Password spraying (online attack)
```bash
echo abc123 > pass.txt; echo 123456 >> pass.txt; echo 'Paw0rd' >> pass.txt
hydra-wizard   # service smb, target 10.1.16.2, username users.txt, password pass.txt
```
- Sprayed a short known-password list across all users to stay under lockout thresholds.
- Found **two accounts sharing the same password**; confirmed by mounting the `HR` share with the recovered credentials.

### Phase 2: Dictionary attack (offline attack)
```bash
john --format=NT --wordlist=/usr/share/seclists/Passwords/xato-net-10-million-passwords.txt ms10-hashes.txt
john --show --format=NT ms10-hashes.txt > dict-cracked.txt
```
Cracked **12** NTLM hashes in seconds; offline attacks ignore account lockout.

### Phase 3: Brute force / incremental attack (offline)
```bash
rm ~/.john/john.pot                                      # clear prior wins for a clean demo
john --format=NT --incremental ms10-hashes.txt
john --format=NT --incremental --max-length=6 ms10-hashes.txt   # ETA: many hours
john --format=NT --incremental --max-length=7 ms10-hashes.txt   # ETA: weeks
```
Each added character multiplies the keyspace by ~95 (ASCII), so cracking time explodes with length.

### Phase 4: Harden the domain policy (PowerShell / AD)
```powershell
Import-Module ActiveDirectory
Get-ADDefaultDomainPasswordPolicy    # baseline: MinLength 7, LockoutThreshold 0, MaxPasswordAge 42
Set-ADDefaultDomainPasswordPolicy -Identity structureality -LockoutThreshold 3
Set-ADDefaultDomainPasswordPolicy -Identity structureality -LockoutDuration 00:15:00
Set-ADDefaultDomainPasswordPolicy -Identity structureality -LockoutObservationWindow 00:15:00
Set-ADDefaultDomainPasswordPolicy -Identity structureality -MinPasswordLength 12
Set-ADDefaultDomainPasswordPolicy -Identity structureality -MaxPasswordAge 365.00:00:00
Set-ADDefaultDomainPasswordPolicy -Identity structureality -MinPasswordAge 3.00:00:00
```

| Setting | Before | After |
|---------|--------|-------|
| MinPasswordLength | 7 | 12 |
| LockoutThreshold | 0 (never) | 3 |
| LockoutDuration | 15 min | 15 min |
| MaxPasswordAge | 42 days | 365 days |


## Finding (RCA)
- **Symptom:** The `HR` share was reachable by multiple accounts and many hashes cracked instantly.
- **Investigation:** Spraying revealed password reuse across accounts; John cracked 12 hashes from a wordlist in seconds.
- **Root Cause:** A weak baseline policy (7-char minimum, **lockout disabled**) plus reused, dictionary-grade passwords.
- **Fix:** Set lockout threshold to 3, raised the minimum length to 12, and extended max age to 365 days per NIST guidance (favoring length over forced rotation).

## Enterprise Remediation
- Enforce length-first policies (12+), screen new passwords against breached-password lists, and prefer passphrases (NIST SP 800-63B).
- Enable account lockout (threshold 3, with observation/duration windows) to blunt online spraying and guessing.
- Deploy MFA so a cracked password is not sufficient on its own.
- Protect credential stores and restrict access to hashes; offline cracking ignores lockout entirely.
- Existing passwords stay non-compliant until changed; optionally force rotation:
  `Get-ADUser -Filter * | Set-ADUser -ChangePasswordAtLogon $True`.

## Lessons Learned
- Spraying is tuned to avoid lockout (few passwords, many accounts), which is why online defenses must watch distributed low-and-slow attempts, not just one noisy account.
- Lockout only helps against **online** attacks; the real defense against offline cracking is hash secrecy plus long, unique passwords.

## Skills & Technologies
Password Spraying, Dictionary Attack, Brute Force, Hydra, John the Ripper, NTLM, Offline vs Online Attacks, Active Directory, PowerShell, Domain Password Policy, Account Lockout, NIST SP 800-63B, MFA, Kali Linux
