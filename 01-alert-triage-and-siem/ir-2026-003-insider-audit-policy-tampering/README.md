# IR-2026-003: Insider Credential Capture and Audit Policy Tampering on a Domain Controller (Lab Scenario)

Wazuh · Windows Event Viewer · OPNsense · Wireshark · Kali Linux

## 1. Document Control & Lab Attribution

| Document ID | Version | Date (UTC) | Analyst | TLP | Frameworks |
|---|---|---|---|---|---|
| IR-2026-003 | v1.0 | 2026-12-09 | SOC Analyst Candidate | TLP:CLEAR | NIST SP 800-61r3 · SANS PICERL · MITRE ATT&CK v20.1 |

**Environment:** Guided investigation of a simulated exploitation in a virtualized CompTIA Security+ lab. The scenario was recorded on 2023-03-31 and the analyst investigated it as a current event. This was not a real incident.
**Source:** CompTIA Security+ lab "Performing Root Cause Analysis" (course lab environment, no public landing page). Challenge answers and lab credentials withheld per platform rules.

## 2. Executive Summary (BLUF)

> [!IMPORTANT]
> **Verdict:** True Positive — P1 (domain administrator account used on a domain controller) | **Confidence:** High

At 00:56 UTC on 2023-04-01, Wazuh rule 60112 reported that auditing was removed on domain controller DC10 using the `jaime` administrator account. Logon events on MS10 show the standard HR user `dylan` made that RDP connection after capturing `jaime`'s password from a plaintext HTTP login. The benign explanation, an administrator working from MS10, was ruled out by logon, badge and workstation evidence. Analyst recommends resetting the account, restoring audit policy, blocking RDP to domain controllers and enforcing TLS.

## 3. Environment & Telemetry Examined

Lab hosts log in Pacific local time. All times below are UTC, converted with the lab's stated offset of 7 hours (local = UTC − 7).

| Source | Host / Sensor | Channel / Artifact path | Collection & integrity |
|---|---|---|---|
| Wazuh alerts | WAZUH server, agents on DC10 (002) and PC10 | Security events: rules 60112, 60104, 92652, 92653 | Read in the dashboard; not exported or hashed (EG-07) |
| Windows Security log | DC10 | Event IDs 4719, 4624 (record 17464) | Read in Event Viewer; not exported or hashed (EG-07) |
| Windows Security log | MS10 | Event IDs 4648, 4624 (record 4176) | Read in Event Viewer; not exported or hashed (EG-07) |
| Mailbox and file system | PC10 | Thunderbird inbox, `C:\Users\jaime\Downloads\proxyset.bat`, Firefox Connection Settings | Read in place; not hashed (EG-07) |
| Firewall log | ROUTER-BORDER (OPNsense) | Firewall > Log Files > Live View (`__timestamp__`, `src`, `dst`, `dstport`, `label`) | Read in place; not exported |
| Script and packet capture | MS10 | `C:\HR\proxy.ps1`, `C:\Users\dylan\Documents\juiceshop.pcapng` (1491 packets) | Opened in place under the administrator account; not hashed (EG-07) |
| Badge, schedule and video records | Facilities | Described in the lab scenario text | Not examined directly; narrative only (EG-05) |

## 4. Hypothesis Evaluation & Deconfliction

| ID | Hypothesis | Supporting evidence | Refuting evidence | Confidence / Status |
|---|---|---|---|---|
| H-1 | `dylan`, a standard HR user, captured `jaime`'s credentials and used them to disable auditing on DC10 | MS10 Security 4648 names `dylan` as the initiator of the `jaime` logon; MS10 4624 (record 4176) shows `dylan` logged on at 00:48:14; Wazuh 92653 and DC10 4624 Logon Type 10 show RDP from 10.1.16.2 (MS10); `juiceshop.pcapng` in `C:\Users\dylan\Documents` holds a cleartext `POST /rest/user/login` (frame 1466) with the `jaime` credentials; `C:\HR\proxy.ps1` sits on MS10; OPNsense passed 10.1.16.2 to 203[.]0[.]113[.]228:80 at 00:54:25 | None found across 6 sources. The sender of the phishing email is unverified (EG-01) | High |
| H-2 | Benign: `jaime`, an authorized administrator, changed audit policy over RDP from MS10 | The credentials are valid and `jaime` holds domain administrator rights | Badge records show no data center entry for `jaime` and MS10 is in the data center; `jaime` normally works at the keyboard on PC10 (10.1.24.101); the 4648 initiator on MS10 is `dylan`; the change removed Success and Failure auditing instead of adjusting it | Refuted |
| H-3 | The credentials were obtained by pass-the-hash | Wazuh rule 92652 "possible pass-the-hash attack" fired on a DC10 NTLM remote logon at 00:55:25 | The capture holds the password in cleartext, which makes hash theft unnecessary; no hash-theft artifact was found, and none was searched for (EG-06) | Low |

> [!NOTE]
> **Decisive deconfliction check:** MS10 event 4648 names `dylan`, not `jaime`, as the account that initiated the RDP session, and badge records place no `jaime` entry in the data center that houses MS10.

## 5. Partitioned Attack Timeline

Responder steps have no recorded time (EG-05). Phishing delivery and script execution on PC10 happened before 00:54:25 UTC but have no recorded time (EG-02), so they are not in the table.

| UTC Timestamp | Partition | Host / Source | Event ID / Artifact | Activity | ATT&CK / Phase |
|---|---|---|---|---|---|
| 2023-04-01 00:32:00 | Pre-Incident | Badge system | Badge log, minute precision | `dylan` enters the data center that houses MS10 | n/a (physical access) |
| 2023-04-01 00:48:14 | Pre-Incident | MS10 | Security 4624, record 4176 | `dylan` logs on at MS10 | n/a (own account) |
| 2023-04-01 00:54:25 | Pre-Incident | ROUTER-BORDER | OPNsense `__timestamp__`, rule 86 "Default allow LAN to any rule" | MS10 (10.1.16.2) connects to 203[.]0[.]113[.]228 on port 80 and the firewall passes it | T1090.001 (Internal Proxy) |
| 2023-04-01 00:55:25 | Pre-Incident | DC10 | Security 4624, Logon Type 10 | Remote interactive logon recorded | T1021.001 (Remote Desktop Protocol) |
| 2023-04-01 00:55:25 | Pre-Incident | DC10 agent 002 | Wazuh 92652 (00:55:25.275) | NTLM remote logon flagged "possible pass-the-hash" | T1550.002 (Pass the Hash), label unconfirmed |
| 2023-04-01 00:55:26 | Pre-Incident | DC10 agent 002 | Wazuh 92653 (00:55:26.619, 00:55:26.635) | `structureality\jaime` logged on over RDP from 10.1.16.2 | T1021.001 (Remote Desktop Protocol), T1078.002 (Domain Accounts) |
| 2023-04-01 00:56:05 | Detection Anchor | DC10 | Security 4719, Wazuh 60112 | First audit-policy change removes Success and Failure auditing; the SOC flash message follows | T1562.002 (Disable Windows Event Logging) |
| Not recorded (1) | Post-Incident | DC10 | `auditpol /get /category:*` | Confirmed the audit policy shows No Auditing | NIST CSF 2.0 Respond (RS.AN) |
| Not recorded (2) | Post-Incident | DC10 | Security records 17526, 17464 | Matched the Wazuh alerts to events 4719 and 4624 | NIST CSF 2.0 Respond (RS.AN) |
| Not recorded (3) | Post-Incident | MS10 | Security 4648, 4624 (record 4176) | Identified `dylan` as the initiator | NIST CSF 2.0 Respond (RS.AN) |
| Not recorded (4) | Post-Incident | PC10 | Mailbox, `proxyset.bat`, Firefox proxy | Found the phishing email, script and proxy change | NIST CSF 2.0 Respond (RS.AN) |
| Not recorded (5) | Post-Incident | ROUTER-BORDER | OPNsense Live View | Tied MS10 to the Juice Shop connection | NIST CSF 2.0 Respond (RS.AN) |
| Not recorded (6) | Post-Incident | MS10 | `proxy.ps1`, `juiceshop.pcapng` | Found the proxy script and the captured credentials | NIST CSF 2.0 Respond (RS.AN) |

Techniques the evidence also supports, with no timestamp: T1566.002 (Spearphishing Link) for the email, T1204.002 (Malicious File) for the script run on PC10, and T1040 (Network Sniffing) for the capture on MS10.

## 6. Technical Analysis

```mermaid
flowchart LR
    PC10["PC10 (jaime workstation)"]
    MS10["MS10 (dylan at console, proxy.ps1, Wireshark)"]
    JS["Juice Shop 203.0.113.228"]
    DC10["DC10 (domain controller)"]
    WZ["Wazuh"]
    PC10 -- "HTTP via Firefox proxy setting" --> MS10
    MS10 -- "HTTP, tcp/80, firewall pass" --> JS
    MS10 -- "RDP as jaime" --> DC10
    DC10 -- "rules 92653, 60112" --> WZ
```

### 6.1 Alert triage in Wazuh
The SOC flash message named rule 60112. The Security events view was set to 2023-03-31 00:00 through 2023-04-01 00:00 and searched for the rule.

```text
60112
```

The alerts list `data.win.eventdata.auditPolicyChanges` values of Success removed and Failure removed, and `data.win.eventdata.subjectUserName` is `jaime`. The last alert carries `data.win.system.eventRecordID` 17526. Removing audit categories is an anti-forensic step: events after the change are not recorded.

A second search pivoted on the account.

```text
jaime
```

Rule 92653 shows `structureality\jaime` logging on over Remote Desktop from 10.1.16.2, which is MS10. Normal practice is for `jaime` to manage domain controllers at the keyboard, and `jaime`'s workstation is PC10. The alert carries record ID 17464.

![Wazuh Security events listing rule 92653 RDP logons for structureality\jaime from 10.1.16.2 at 17:55:26 lab time, rule 92652 NTLM logon flagged as possible pass-the-hash at 17:55:25, and rule 60104 at 17:55:29](./assets/wazuh-rdp-ntlm-alerts.png)

### 6.2 Confirmation on DC10
```text
auditpol /get /category:*
```

The audit policy shows No Auditing. In Event Viewer (Security), searching for record 17526 returned an event 4719, the last of a series that triggered the Wazuh alerts. Searching for record 17464 returned a 4624 with Logon Type 10 (RemoteInteractive), which is Remote Desktop.

![DC10 Event Viewer showing event 4624 with Logon Type 10, logged 5:55:25 PM lab time](./assets/dc10-event-4624-logon-type-10.png)

### 6.3 Pivot to MS10
Searched the MS10 Security log for `5:55`, then for `jaime`. The match is event 4648 (a logon with explicit credentials), and its Account Name field names `dylan` as the initiator, a standard HR user. A 4624 (record 4176) shows `dylan` logged on at 17:48:14 lab time, which is 00:48:14 UTC. The lab text reports the badge entry at 17:32 and video footage of `dylan` at the data center entrance.

### 6.4 Credential theft path on PC10
`jaime`'s mailbox held one message, "Grab you free juice!", with a "System Update" link and a link to the Juice Shop site.

```text
Link target: hxxp://10[.]1[.]24[.]142/newproxy.bat
```

```text
cd c:\ && dir /s proxyset.bat
type c:\Users\jaime\Downloads\proxyset.bat
```

`proxyset.bat` sits in `C:\Users\jaime\Downloads`, and the script sets the Firefox proxy to 10.1.16.2 (MS10). Firefox Connection Settings confirm the change. Browsing to `juiceshop.com` from PC10 now times out, because the proxy no longer answers. The lure host 10.1.24.142 does not answer ping, which is weak evidence (EG-04).

### 6.5 Firewall confirmation on ROUTER-BORDER
`ping juiceshop.com -c 1` from Kali resolved the site to 203[.]0[.]113[.]228. In OPNsense Live View, the filter `dst contains 203[.]0[.]113[.]228` combined with `src` isolated each source.

| `src` filter | Result |
|---|---|
| 10.1.24.101 (PC10) | One ICMP event; no direct web connection |
| 10.1.16.2 (MS10) | Several events, including TCP to port 80 |

```text
__timestamp__   2023-04-01T00:54:25
action          pass
dir             in
interface_name  lan
label           Default allow LAN to any rule
protoname       tcp
src             10.1.16.2
srcport         1696
dst             203.0.113.228
dstport         80
```

The destination port is 80, so the session was plaintext. The firewall logs UTC, so 2023-04-01T00:54:25 is 17:54:25 lab time and fits the timeline.

![OPNsense detailed rule info showing a pass event from 10.1.16.2 to 203[.]0[.]113[.]228 on port 80 at 2023-04-01T00:54:25](./assets/opnsense-ms10-to-juiceshop-pass.png)

### 6.6 Proxy script and captured credentials on MS10
```text
cd c:\ && dir /s proxy*
type c:\HR\proxy.ps1
dir /s *.pcapng
```

`proxyset.bat` is not on MS10, but `proxy.ps1` is in `C:\HR`, and `juiceshop.pcapng` is in `C:\Users\dylan\Documents`. In Wireshark the capture holds 1491 packets.

```text
http.request.method == "POST"
```

Two frames matched. Frame 1466 is `POST /rest/user/login` from 10.1.16.2 to 203[.]0[.]113[.]228, TCP 1695 to 80, and its JSON body carries the credentials in cleartext.

```json
{"email":"jaime@structureality.com","password":"REDACTED_PASSWORD"}
```

This is the credential used for the RDP session on DC10. The password in the screenshot is blacked out.

![Wireshark juiceshop.pcapng filtered to HTTP POST, frame 1466 login request from 10.1.16.2 to 203[.]0[.]113[.]228 with the password bytes redacted](./assets/wireshark-juiceshop-login-post.png)

## 7. Evidence Gaps & Limitations

| Gap ID | Question not answered | Technical cause | Data source / control to close it |
|---|---|---|---|
| EG-01 | Who sent the phishing email, and was the sender spoofed? | Message headers were not examined; the lab text assumes `dylan` sent it | Full headers (SPF, DKIM, DMARC), mail gateway logs |
| EG-02 | When was the email delivered and the script run? | No timestamps were recorded for PC10 | Mail server logs, PC10 process and file creation times |
| EG-03 | What did `dylan` do on DC10 after auditing was removed? | Auditing was off, so the Security log has no record; the lab says this is unanswered | EDR telemetry, network flow data, off-host log forwarding |
| EG-04 | Is 10.1.24.142 a real host, and does the lure link match the file on PC10? | Ping is unreliable; the link ends in `newproxy.bat` while the file on disk is `proxyset.bat` | Port scan, DHCP and ARP history, a download record from the browser |
| EG-05 | Were the badge and video records accurate, and when did each responder step happen? | These records are lab narrative text; no time was recorded for analyst actions | Facilities exports, case-management timestamps |
| EG-06 | Was pass-the-hash used in addition to the cleartext password? | Rule 92652 was not investigated; the logon type for the `dylan` session on MS10 was not captured | LSASS and NTLM telemetry, the 4624 detail fields for each logon |
| EG-07 | Were the artifacts unchanged by the analysis? | No hashes were taken, and files were opened live | SHA-256 before analysis, read-only copies, evidence log |
| EG-08 | Why do the sources show 17:55:25, 17:55:26 and 17:55:28? | The lab-recorded RDP time is 17:55:28; Event Viewer and Wazuh show earlier values; not reconciled | Source clock sync status, Wazuh `@timestamp` versus the `systemTime` field |

## 8. Defanged IOCs & Artifacts

> [!CAUTION]
> **OPSEC:** Network indicators are defanged per IETF draft-grimminck-safe-ioc-sharing (`hxxps`, `[.]`, `[@]`, `[:]`). Do not upload internal samples or memory images to public sandboxes, and do not notify affected users over potentially compromised channels.

| Type | Defanged value | Context / stage observed | Verification |
|---|---|---|---|
| IPv4 | 203[.]0[.]113[.]228 | Juice Shop host and destination of the plaintext login (6.5, 6.6) | Not checked |
| Domain | juiceshop[.]com | Site linked in the lure; credentials were typed here (6.4) | Not checked |
| URL | hxxp://10[.]1[.]24[.]142/newproxy.bat | Link target in the phishing email (6.4) | Not checked |
| IPv4 (internal) | 10[.]1[.]16[.]2 | MS10: proxy, sniffer and RDP source; documents lateral movement (6.1, 6.5) | Not checked |
| IPv4 (internal) | 10[.]1[.]24[.]142 | Host in the lure URL; no ping response (6.4) | Not checked |
| Email | jaime[@]structureality[.]com | Lab victim account whose credentials were exposed (6.6) | Not checked |
| File name | `proxyset.bat` (`C:\Users\jaime\Downloads`) | Script that set the Firefox proxy (6.4) | Hash not computed (EG-07) |
| File name | `proxy.ps1` (`C:\HR`) | PowerShell script on MS10 (6.6) | Hash not computed (EG-07) |
| File name | `juiceshop.pcapng` (`C:\Users\dylan\Documents`) | Capture that holds the credentials (6.6) | Hash not computed (EG-07) |

## 9. Containment, Eradication & Recovery

> [!WARNING]
> Hash `proxy.ps1`, `juiceshop.pcapng` and the Security logs on DC10 and MS10 before removing or resetting anything. Deleting them destroys the only evidence of how the credential was taken.

| Phase (NIST) | Priority | Action | Adversary capability closed | Owner & SLA | Status |
|---|---|---|---|---|---|
| Containment (RS.MI) | P1 | Reset the `jaime` password, end its sessions and disable `dylan` pending HR and legal review | T1078.002 | Identity team, 1 hour | Recommended |
| Containment (RS.MI) | P1 | Reapply the audit policy to DC10 through Group Policy so a local `auditpol` change reverts | T1562.002 | Directory team, 4 hours | Recommended |
| Containment (RS.MI) | P2 | Isolate MS10 and preserve its disk and the packet capture | T1040, T1090.001 | SOC Tier 2, 4 hours | Recommended |
| Eradication (RS.MI) | P2 | Remove `proxy.ps1`, the capture and unneeded sniffers from servers; push a browser policy that blocks proxy changes on clients | T1090.001, T1040 | Server team, 1 day | Recommended |
| Eradication (RS.MI) | P2 | Block RDP to domain controllers except from a jump host, and deny interactive logon to non-administrators on servers | T1021.001 | Network team, 7 days | Recommended |
| Eradication (RS.MI) | P3 | Restrict data center access to administrators | Console access to MS10 | Facilities, 7 days | Recommended |
| Recovery (RC.RP) | P2 | Review domain administrator activity on DC10 after 00:56:05 UTC from other telemetry | T1078.002 | SOC Tier 2, 1 day | Recommended |
| Improvement (ID.IM) | P3 | Enforce TLS on login pages, allow-list scripts, add phishing awareness training and a credential manager | T1040, T1566.002, T1204.002 | Security team, 30 days | Recommended |

## 10. Detection Engineering & Lessons Learned

No Sigma rule was written for this case. Wazuh rules 60112 and 92653 already fired.

- Wazuh tagged the same logon as RDP (92653) and as possible pass-the-hash (92652), while the capture shows a cleartext password → treat rule technique labels as leads and confirm them against the source artifact → improves Section 4.
- The credential theft depended on one plaintext HTTP login → enforce TLS for web logins and block cleartext authentication → improves Sections 6 and 9.
- Alerting fired after auditing was already removed → alert on event 4719 and on RDP into domain controllers from non-jump-host sources → improves Section 5.

**Interview talking points**
- Hardest hypothesis to rule out: H-3, pass-the-hash. The rule fired, but the cleartext capture explains the credential, so I graded it Low instead of dismissing it.
- Biggest evidence gap and how I'd close it: EG-03, because auditing was off. I would use EDR telemetry and off-host log forwarding.
- What I'd do differently: record a time for every step, hash the files first and check the email headers (EG-01, EG-05, EG-07).
