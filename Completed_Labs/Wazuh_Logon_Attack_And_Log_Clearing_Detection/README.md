# Incident Detection with Wazuh: Logon Attacks and Log Clearing

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
**Wazuh** · **Hydra** · **Windows Server 2019** · **MITRE ATT&CK**

> Guided **attack simulation + detection** lab, completed in an isolated virtualized CompTIA Security+ lab environment using the default Wazuh rule set.

## Scenario & Objective
Simulated password guessing, administrative share access and event log clearing against a domain controller, then located the resulting Wazuh alerts to exercise the detection phase of incident response.

**SOC case report:** [IR-2026-001](../../01-alert-triage-and-siem/ir-2026-001-wazuh-password-guessing/README.md) covers the same lab as an incident report.

## Environment
| Host | OS | Role |
|------|----|------|
| KALI | Kali Linux | Attack source and Wazuh dashboard access |
| WAZUH (`10.1.16.242`) | Ubuntu Server | Wazuh manager and dashboard |
| DC10 (`10.1.16.1`) | Windows Server 2019 | Domain controller, monitored by a Wazuh agent |

## Execution Methodology

### Phase 1: Password guessing over RDP
Built a wordlist with the lab password planted at line 57, so the attack was guaranteed to succeed, then ran Hydra against the domain `administrator` account.

```bash
sed '57i\REDACTED_LAB_PASSWORD' /usr/share/seclists/Passwords/500-worst-passwords.txt > passlist.txt
hydra -t 1 -V -f -l administrator -P passlist.txt rdp://10.1.16.1
```

Hydra stopped at the first valid guess (attempt 57). Wazuh recorded the failures under rule `60122` and the successful logon under rule `92652`.

### Phase 2: Administrative share access
```bash
mkdir /mnt/dc10-c
mount -o username=jaime //10.1.16.1/c$ /mnt/dc10-c          # fails
mount -o username=administrator //10.1.16.1/c$ /mnt/dc10-c  # succeeds
```

### Phase 3: Anti-forensics
Cleared the Security log on DC10 through Event Viewer.

### Phase 4: Alert review
Filtered DC10's Security events in the Wazuh dashboard by rule ID.

| Rule ID | Detects | Triggered by |
|---------|---------|--------------|
| `60122` | Logon failure (unknown user or bad password) | Hydra guesses, failed `C$` mount |
| `60106` | Logon success | Successful `C$` mount |
| `92652` | Successful logon, tagged T1550.002 (Pass the Hash) | Successful Hydra guess |
| `63103` | Windows log cleared | Security log clearing |

## Finding (RCA): Misattributed ATT&CK technique
- **Symptom:** Rule `92652` labeled the successful logon as **T1550.002, Pass the Hash**.
- **Investigation:** Compared the label with the known stimulus: a Hydra wordlist attack using cleartext password guesses. No hash was stolen or replayed.
- **Root Cause:** The default rule infers a technique from the logon event. That event alone does not prove how the attacker obtained access.
- **Fix:** Treat the ATT&CK tag as a lead, not a verdict. Confirm against raw event data and the surrounding failures; the activity here is password guessing (T1110.001).

## Enterprise Remediation
- Enforce account lockout and long passphrases; block commonly used passwords.
- Remove RDP and SMB reachability to domain controllers except from management hosts, and require MFA for privileged remote logon.
- Add a correlation rule that raises severity when many `60122` failures are followed by a success from the same source.
- Forward logs off-host in near real time so clearing the local log does not destroy the evidence, and alert on every log-clear event.
- Restrict who holds the right to manage audit and security logs.

## Lessons Learned
- Detection quality depends on what the source host audits; the SIEM cannot alert on events that are never logged.
- Default rule descriptions, levels and ATT&CK mappings need validation before an analyst acts on them.

## Skills & Technologies
Wazuh, SIEM, Incident Response, Detection and Analysis, Log Analysis, Windows Security Events, Hydra, Password Guessing, RDP, SMB, Anti-Forensics, MITRE ATT&CK, Alert Triage, Kali Linux, Windows Server 2019
