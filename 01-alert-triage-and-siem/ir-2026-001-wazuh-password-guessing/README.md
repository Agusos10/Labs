# IR-2026-001: Domain Administrator Password Guessing and Log Clearing (Lab Simulation)

Wazuh · Hydra · Windows Server 2019 · Kali Linux

## 1. Document Control & Lab Attribution

| Document ID | Version | Date (UTC) | Analyst | TLP | Frameworks |
|---|---|---|---|---|---|
| IR-2026-001 | v1.0 | 2026-12-08 | SOC Analyst Candidate | TLP:CLEAR | NIST SP 800-61r3 · SANS PICERL · MITRE ATT&CK v20.1 |

**Environment:** Guided attack simulation in a virtualized CompTIA Security+ lab. The analyst ran both the attack steps and the alert review. This was not a real incident.
**Source:** [CompTIA](https://www.comptia.org) Security+ lab "Incident Response: Detection". Challenge answers withheld per platform rules.

## 2. Executive Summary (BLUF)

> [!IMPORTANT]
> **Verdict:** True Positive — P1 (domain administrator on a domain controller) | **Confidence:** High

Password guessing over RDP obtained the domain administrator password on lab domain controller DC10. Wazuh detected the failures and the successful logon, but tagged the success as Pass the Hash, which the evidence refutes. The same account then opened the `C$` administrative share, and the DC10 Security log was later cleared. Analyst recommends resetting the account, restricting RDP and SMB to the domain controller, and forwarding logs off-host.

## 3. Environment & Telemetry Examined

| Source | Host / Sensor | Channel / Artifact path | Collection & integrity |
|---|---|---|---|
| Wazuh alerts (default rules) | DC10 agent, WAZUH server | Security events view, rules 60122, 60106, 92652, 63103 | Read in the dashboard; not exported or hashed (EG-02) |
| Hydra console output | KALI | `hydra -V` terminal output | Read in place; not saved (EG-02) |

```mermaid
flowchart LR
    KALI[KALI attacker] -->|RDP 3389| DC10[DC10 domain controller]
    KALI -->|SMB 445| DC10
    DC10 -->|Wazuh agent events| WAZUH[WAZUH server]
```

## 4. Hypothesis Evaluation & Deconfliction

| ID | Hypothesis | Supporting evidence | Refuting evidence | Confidence / Status |
|---|---|---|---|---|
| H-1 | Dictionary password guessing against `administrator` | Hydra output: valid guess on attempt 57; rule 60122 failures followed by rule 92652 success | None found in Hydra output or Wazuh alerts | High |
| H-2 | Legitimate administrator logon or routine domain controller activity | Rule 60106 successes are common on a domain controller; the account is a real administrator account | Rule 92652 success follows a run of rule 60122 failures matching the Hydra wordlist attempts | Refuted |
| H-3 | Pass the Hash, as tagged by rule 92652 (T1550.002) | Rule 92652 ATT&CK tag | Hydra submitted cleartext wordlist guesses; no hash was taken or replayed | Refuted |

> [!NOTE]
> **Decisive deconfliction check:** Analyst checked the `administrator` account and source address 10[.]1[.]16[.]66 (KALI), and compared the alerts with the Hydra run. The alert's technique tag did not match what produced the logon. See EG-03 on the source address.

## 5. Partitioned Attack Timeline

Absolute times were not recorded (EG-01). Rows are in the order the lab performed them.

| UTC Timestamp | Partition | Host / Source | Event ID / Artifact | Activity | ATT&CK / Phase |
|---|---|---|---|---|---|
| Not recorded (1) | Pre-Incident | KALI to DC10 | Rule 60122 | Repeated failed RDP guesses against `administrator` | T1110.001 (Password Guessing) |
| Not recorded (2) | Pre-Incident | KALI to DC10 | Rule 92652, Hydra output | Guess 57 succeeded | T1110.001 (Password Guessing) |
| Not recorded (3) | Detection Anchor | WAZUH | Rule 92652 | Analyst identified the successful logon after the failures | NIST CSF 2.0 Detect (DE.AE) |
| Not recorded (4) | Post-Incident | KALI to DC10 | Rule 60122 | `C$` mount as `jaime` failed | T1021.002 (SMB/Windows Admin Shares) |
| Not recorded (5) | Post-Incident | KALI to DC10 | Rule 60106 | `C$` mount as `administrator` succeeded | T1021.002 (SMB/Windows Admin Shares) |
| Not recorded (6) | Post-Incident | DC10 | Rule 63103 | Security log cleared from the DC10 console | T1685.005 (Clear Windows Event Logs) |

## 6. Technical Analysis

### 6.1 Credential Access: password guessing
Hydra recovered the administrator password from a wordlist. The lab planted the password at line 57, so success was guaranteed.

```bash
sed '57i\REDACTED_LAB_PASSWORD' /usr/share/seclists/Passwords/500-worst-passwords.txt > passlist.txt
hydra -t 1 -V -f -l administrator -P passlist.txt rdp://10.1.16.1
```

The failures (rule 60122) followed by a success (rule 92652) show guessing that ended in valid access.

### 6.2 Alert validation: technique tag
Rule 92652 mapped the success to T1550.002 (Pass the Hash).

```text
Wazuh dashboard > Security events > agent DC10 (001) > search: 92652
```

Pass the Hash replays a stolen password hash. This logon came from cleartext guesses, so T1110.001 is the correct mapping.

### 6.3 Lateral Movement: administrative share
The non-administrator attempt failed and the administrator attempt succeeded.

```bash
mount -o username=jaime //10.1.16.1/c$ /mnt/dc10-c
mount -o username=administrator //10.1.16.1/c$ /mnt/dc10-c
```

The guessed credential gives file access to the domain controller's system drive.

### 6.4 Anti-forensics: log clearing
The Security log was cleared through Event Viewer on DC10.

```text
Wazuh dashboard > Security events > agent DC10 (001) > search: 63103
```

Wazuh still alerted on the clearing, so the action itself left evidence off the host.

## 7. Evidence Gaps & Limitations

| Gap ID | Question not answered | Technical cause | Data source / control to close it |
|---|---|---|---|
| EG-01 | When did each event occur, and how long did detection take? | Timestamps were not recorded during the lab | Export alerts with timestamps; synchronize hosts with NTP |
| EG-02 | Can the evidence be re-verified? | Alerts and Hydra output were not exported or hashed | Export alert JSON and terminal output; record SHA-256 |
| EG-03 | Does the alert's source address match KALI? | The KALI address comes from the same lab environment's other exercise notes; the raw alert field was not captured | Raw event `IpAddress` field and `ip addr` output from KALI |
| EG-04 | What was read or changed through `C$`? | No file access auditing was reviewed | Object access auditing on sensitive paths |

## 8. Defanged IOCs & Artifacts

> [!CAUTION]
> **OPSEC:** Network indicators are defanged per IETF draft-grimminck-safe-ioc-sharing (`hxxps`, `[.]`, `[@]`, `[:]`). Do not upload internal samples or memory images to public sandboxes, and do not notify affected users over potentially compromised channels.

| Type | Defanged value | Context / stage observed | Verification |
|---|---|---|---|
| IPv4 (source) | 10[.]1[.]16[.]66 | KALI, source of the guessing and `C$` access (lateral movement) | Not checked against the raw alert (EG-03) |
| Account | `administrator` | Guessed account, later used for `C$` | Observed in Hydra output |

## 9. Containment, Eradication & Recovery

| Phase (NIST) | Priority | Action | Adversary capability closed | Owner & SLA | Status |
|---|---|---|---|---|---|
| Containment (RS.MI) | P1 | Reset the administrator password and end its sessions | Reuse of the guessed credential | Identity team, 1 hour | Recommended |
| Containment (RS.MI) | P1 | Block RDP and SMB to DC10 except from management hosts | T1021.001, T1021.002 | Network team, 1 hour | Recommended |
| Eradication (RS.MI) | P2 | Review DC10 for new accounts, services and scheduled tasks | Persistence after administrator access | SOC Tier 2, 24 hours | Recommended |
| Recovery (RC.RP) | P2 | Restore access once the review is clean, and monitor the account | Return of the same actor | SOC, 7 days | Recommended |
| Improvement (ID.IM) | P3 | Enforce lockout, banned-password list and MFA for privileged logon | T1110.001 | Identity team, 30 days | Recommended |

## 10. Detection Engineering & Lessons Learned

- Default rule tagged guessing as Pass the Hash → correlate failures followed by success and map it to T1110.001 → improves Section 4.
- No times or exports were kept → capture both while investigating → improves Sections 5 and 7.
- Log clearing was still visible in Wazuh → keep forwarding events off-host and alert on every clear → improves Section 9.

**Interview talking points**
- Hardest hypothesis to rule out: Pass the Hash, because the SIEM asserted it. The known method of access refuted it.
- Biggest evidence gap and how I'd close it: EG-01, by exporting timestamped alerts before moving to the next step.
- What I'd do differently: record the raw event's source address and logon type for rule 92652.
