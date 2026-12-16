# IR-2026-004: High CPU Consumption by an Unexpected Process While SOAR Was Offline (Lab Scenario)

Task Manager · PowerShell · MetaDefender · Samba · Kali Linux

## 1. Document Control & Lab Attribution

| Document ID | Version | Date (UTC) | Analyst | TLP | Frameworks |
|---|---|---|---|---|---|
| IR-2026-004 | v1.0 | 2026-12-15 | SOC Analyst Candidate | TLP:CLEAR | NIST SP 800-61r3 · SANS PICERL · MITRE ATT&CK v20.1 |

**Environment:** Guided playbook exercise in a virtualized CompTIA Security+ lab. The process was started by a lab script that the analyst ran. This was not a real incident.
**Source:** CompTIA Security+ lab "Using a Playbook" (course lab environment, no public landing page). Lab credentials withheld.

## 2. Executive Summary (BLUF)

> [!IMPORTANT]
> **Verdict:** Inconclusive — P3 (unexpected process on one workstation, no confirmed compromise) | **Confidence:** Low-Medium

The lab SIEM reported PC10's CPU near 100% while SOAR was offline. Analyst traced the load to `HeavyLoad.exe` in `C:\Users`, owned by `Guest`, and terminated it. MetaDefender did not know the hash as malware, and the lab describes the file as a copy of a legitimate stress tool, so malicious intent is not established. The file was archived and copied to a quarantine host. Removal and the SOC incident report remain recommended.

## 3. Environment & Telemetry Examined

| Source | Host / Sensor | Channel / Artifact path | Collection & integrity |
|---|---|---|---|
| SIEM alert | Lab SIEM | CPU consumption alert on PC10 | Described in the lab scenario; not examined directly (EG-01) |
| Process list | PC10 | Task Manager, details view | Viewed live; no memory capture (EG-02) |
| File system | PC10 | `C:\Users\HeavyLoad.exe`, file owner | SHA-256 taken before archiving; output value not recorded (EG-03) |
| Reputation lookup | MetaDefender | Hash search | Hash only; file not uploaded |

## 4. Hypothesis Evaluation & Deconfliction

| ID | Hypothesis | Supporting evidence | Refuting evidence | Confidence / Status |
|---|---|---|---|---|
| H-1 | `HeavyLoad.exe` is malicious code running on PC10 | Task Manager shows it consuming most CPU; the SIEM alert calls the level abnormal for PC10; file owner is `Guest` | MetaDefender does not know the hash as malware; the lab notes describe the file as a copy of JAM Software HeavyLoad | Low |
| H-2 | Benign: a legitimate stress-testing tool was run for testing | A `HeavyLoad.exe` install directory exists under `C:\Program Files\JAM Software`; MetaDefender result; lab script `Playbook-Lab.ps1` started the process | The running copy sat in `C:\Users` and was owned by `Guest`; no change record was examined (EG-04) | Low-Medium |
| H-3 | Someone using the `Guest` account placed the tool to exhaust the host | File owner is `Guest` | No `Guest` logon events were examined (EG-05); the process was started by the lab script | Low |

> [!NOTE]
> **Decisive deconfliction check:** none was conclusive. A change ticket or an owner for the `C:\Users` copy would separate H-2 from H-3, and neither was available.

## 5. Partitioned Attack Timeline

The lab recorded no clock times, so rows show order only (EG-01).

| UTC Timestamp | Partition | Host / Source | Event ID / Artifact | Activity | ATT&CK / Phase |
|---|---|---|---|---|---|
| Not recorded (1) | Pre-Incident | PC10 | `Playbook-Lab.ps1` | Simulated process started | n/a (lab setup) |
| Not recorded (2) | Detection Anchor | Lab SIEM | CPU alert | CPU at or near 100% reported; SOAR offline | T1496.001 (Compute Hijacking), unconfirmed |
| Not recorded (3) | Post-Incident | PC10 | Task Manager | Identified `HeavyLoad` | PICERL Identification |
| Not recorded (4) | Post-Incident | PC10 | Task Manager | Terminated the process | PICERL Containment |
| Not recorded (5) | Post-Incident | PC10, MetaDefender | `Get-FileHash`, hash search | Hashed the file and checked reputation | PICERL Identification |
| Not recorded (6) | Post-Incident | PC10 | File security properties | Owner found to be `Guest` | PICERL Identification |
| Not recorded (7) | Post-Incident | PC10, KALI | `HeavyLoad.zip` | Archived and copied to quarantine | PICERL Containment |

## 6. Technical Analysis

**Identification.** Sorting Task Manager by CPU showed `HeavyLoad` as the top consumer. It was then ended from the same view.

**Location and hash.** A recursive search for the file name, then a SHA-256:

```powershell
cd c:; Get-ChildItem -Path "C:\" -Recurse -File -ErrorAction SilentlyContinue | Where-Object { $_.Name -eq "HeavyLoad.exe" }
Get-FileHash -Path "c:\Users\HeavyLoad.exe" -Algorithm SHA256 > c:\Users\HeavyLoad-Hash.txt
```

The hash lets the file be checked and tracked without executing or uploading it.

**Reputation and ownership.** MetaDefender returned no malware verdict. The file's Advanced Security Settings named `Guest` as owner, which is unusual for an installed tool.

**Quarantine.** The executable and hash file were zipped, moved to `C:\`, and copied to a Samba share on KALI:

```text
net use z: \\10.1.16.66\quarantine /user:root
copy HeavyLoad.zip z:\HeavyLoad.zip
net use z: /delete
unzip -t HeavyLoad.zip
```

`unzip -t` tests the archive's internal integrity on arrival. It does not compare the file with the original hash.

## 7. Evidence Gaps & Limitations

| Gap ID | Question not answered | Technical cause | Data source / control to close it |
|---|---|---|---|
| EG-01 | When did the CPU spike start and when was each action taken? | No timestamps recorded; the SIEM alert was narrative only | SIEM alert export, case-management timestamps |
| EG-02 | What launched the process, with what command line, and did it open connections? | Process was terminated without a memory or process capture | Sysmon Event ID 1 and 3, memory image |
| EG-03 | Does the quarantined copy match the looked-up hash? | The `Get-FileHash` output was not recorded; only the lab-supplied lookup value is known | Record the hash and recompute it on KALI |
| EG-04 | Was the tool authorized? | No change or software inventory records | Change tickets, software inventory |
| EG-05 | Who used the `Guest` account and when? | Logon events not reviewed | Security Event IDs 4624 and 4625 |
| EG-06 | Would the process have persisted or returned? | No persistence check; file removal not recorded | Autoruns, scheduled tasks, services review |

## 8. Defanged IOCs & Artifacts

> [!CAUTION]
> **OPSEC:** Network indicators are defanged per IETF draft-grimminck-safe-ioc-sharing (`hxxps`, `[.]`, `[@]`, `[:]`). Do not upload internal samples or memory images to public sandboxes, and do not notify affected users over potentially compromised channels.

| Type | Defanged value | Context / stage observed | Verification |
|---|---|---|---|
| SHA-256 | 705204f80158bfbf9216a19bc2cb25a392ff028ce028745ac16f543b6290ec81 | Lab-supplied value searched for `HeavyLoad.exe` (EG-03) | MetaDefender: unknown or not known malware |
| File path | `C:\Users\HeavyLoad.exe` | Unexpected copy, owned by `Guest` | Observed on PC10 |
| File path | `C:\HeavyLoad.zip` | Quarantine archive | Copied to KALI |

No external network indicators were observed.

## 9. Containment, Eradication & Recovery

> [!WARNING]
> Capture memory and process details before ending a suspicious process or deleting its file. Both actions destroy evidence.

| Phase (NIST) | Priority | Action | Adversary capability closed | Owner & SLA | Status |
|---|---|---|---|---|---|
| Containment (RS.MI) | P2 | Terminate `HeavyLoad` | CPU exhaustion (T1496.001, unconfirmed) | Analyst, immediate | Done (lab) |
| Containment (RS.MI) | P2 | Archive with hash and copy to quarantine host | Preserves the sample off the affected host | Analyst, 1 hour | Done (lab) |
| Eradication (RS.MI) | P2 | Delete `C:\Users\HeavyLoad.exe` and check for relaunch | Re-execution | Analyst, 4 hours | Recommended |
| Eradication (RS.MI) | P2 | Disable `Guest` and review its logons | Unattributed account use | Identity team, 1 day | Recommended |
| Recovery (RC.RP) | P3 | Confirm CPU is back to baseline and restore SOAR | Manual-only response | SOC, 1 day | Recommended |
| Improvement (ID.IM) | P3 | Block execution from user-writable paths; replace `root` on the quarantine share | Unapproved binaries; privileged credential exposure | Security team, 30 days | Recommended |

## 10. Detection Engineering & Lessons Learned

No Sigma rule was written for this case.

- The process was ended before anything about it was recorded → add a capture step to the playbook ahead of termination → improves Sections 5 and 7.
- The quarantine share used `root` → use a write-only service account → improves Sections 6 and 9.
- The hash was saved but never compared after transfer → add a hash check on the quarantine host → improves Section 6.

**Interview talking points**
- Hardest hypothesis to rule out: benign tool use (H-2), because the binary is legitimate but its location and owner are not.
- Biggest evidence gap: EG-02. I would capture process tree and memory before terminating.
- What I'd do differently: record times and hashes at every step and verify the hash after quarantine.
