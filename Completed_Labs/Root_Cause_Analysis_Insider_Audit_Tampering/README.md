# Root Cause Analysis: From a Wazuh Audit-Policy Alert to an Insider Credential Capture

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
**Wazuh** · **Windows Event Viewer** · **OPNsense**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment. The scenario is a recorded simulation, not a real incident.

## Scenario & Objective
The SOC reported that auditing policies on domain controller DC10 had changed. Investigated the alert across five systems to find the root cause, the account behind it and how that account's credentials were obtained.

**SOC case report:** [IR-2026-003](../../01-alert-triage-and-siem/ir-2026-003-insider-audit-policy-tampering/README.md) covers the same lab as an incident report, with the hypothesis matrix, timeline and evidence gaps.

## Environment
| Host | OS / Platform | Address | Role in the investigation |
|------|---------------|---------|---------------------------|
| KALI | Kali Linux | DHCP | Analyst workstation |
| WAZUH | Ubuntu Server, Wazuh platform | 10.1.16.242 | Alert source (agents on DC10 and PC10) |
| DC10 | Windows Server 2019 | Not recorded | Domain controller where auditing was removed |
| MS10 | Windows Server 2016 | 10.1.16.2 | Origin of the RDP session, proxy and sniffer |
| PC10 | Windows Server 2019 (client) | 10.1.24.101 | `jaime`'s workstation |
| ROUTER-BORDER | OPNsense firewall | 10.1.128.253 | Internet-facing firewall log |

## Execution Methodology

### Phase 1: Triage the alert in Wazuh
1. Set the Security events time range to 2023-03-31 through 2023-04-01.
2. Searched rule `60112`. The alerts report audit policy changes of Success removed and Failure removed, made by the `jaime` account.
3. Searched `jaime` and found rule `92653`: a Remote Desktop logon from 10.1.16.2 (MS10), a host `jaime` does not normally use. `jaime` manages domain controllers at the keyboard from PC10.

### Phase 2: Confirm on DC10
```text
auditpol /get /category:*
```
The policy shows No Auditing. In Event Viewer, Wazuh's record IDs matched an event 4719 (audit policy changed) and a 4624 with Logon Type 10 (RemoteInteractive, meaning Remote Desktop).

### Phase 3: Pivot to MS10
Searching the Security log around 5:55 PM lab time found an event 4648 (logon with explicit credentials) that names `dylan`, a standard HR user, as the initiator. A 4624 showed `dylan` logged on at 17:48:14. The lab's badge records place `dylan` in the data center at 17:32 and none for `jaime`.

### Phase 4: Find the entry point on PC10
`jaime`'s inbox held one phishing message with a download link and a link to a Juice Shop website. A downloaded batch script sat in `C:\Users\jaime\Downloads` and had pointed Firefox's proxy at MS10.

```text
cd c:\ && dir /s proxyset.bat
```

### Phase 5: Confirm the proxy path on the firewall
In OPNsense Live View, filtered on the Juice Shop address and then on each source. PC10 made no direct connection, while MS10 made several on port 80 (plaintext HTTP). The firewall logs UTC, which is lab time plus 7 hours.

### Phase 6: Recover the stolen credential on MS10
```text
cd c:\ && dir /s proxy*
dir /s *.pcapng
```
A PowerShell proxy script was in `C:\HR`, and a Wireshark capture was in `dylan`'s Documents folder. The display filter `http.request.method == "POST"` isolated a login request to the Juice Shop site with `jaime`'s email and password in cleartext. The password is not reproduced here.

## Finding (RCA): Audit policy removed on a domain controller
- **Symptom:** The SOC flash message reported changed audit policies on DC10 (Wazuh rule 60112).
- **Investigation:** Followed the alert to the `jaime` RDP logon from MS10, then to the MS10 logon events, the phishing email and proxy script on PC10, the firewall log and the packet capture on MS10.
- **Root Cause:** `jaime` received a phishing email, ran a script that routed the browser through MS10 and entered credentials on a site over plaintext HTTP. A user with data center access and Wireshark on MS10 captured the login and used it to connect to DC10 by RDP.
- **Fix:** Enforce TLS, restrict script execution, lock browser proxy settings, remove interactive and RDP access paths to servers, and force audit policy from Group Policy.

## Enterprise Remediation
- Train all staff, administrators included, to spot social engineering.
- Block scripts that are not pre-approved with an allow-listing execution filter.
- Prevent users and clients from changing proxy settings.
- Keep non-administrators out of the data center and out of interactive logon on servers.
- Stop administrators from using RDP to servers; use a jump host with MFA.
- Provide a credential manager so credentials for one site are not typed into another.
- Enforce HTTPS for web logins so a capture yields ciphertext.
- Apply audit policy through Group Policy and alert on event 4719.

## Lessons Learned
- A rule's technique label is a lead, not a conclusion. Wazuh also flagged a possible pass-the-hash on the same logon, but the capture showed a plaintext password.
- Firewall logs use UTC while the Windows hosts use Pacific time. Convert before building the timeline.
- Logon types separate keyboard (2) from remote desktop (10). The type, together with the source IP, showed that the RDP session did not come from `jaime`'s own workstation.
- Two questions stay open, as in many real cases: why `dylan` did it, and what `dylan` did after auditing went off.

## Skills & Technologies
Root Cause Analysis, Incident Response, Wazuh, SIEM Alert Triage, Windows Event Logs, Event ID 4719, Event ID 4624, Event ID 4648, Logon Type Analysis, Insider Threat, Phishing Analysis, Anti-Forensics Detection, Firewall Log Analysis, OPNsense, Wireshark, Credential Theft, Network Forensics, Timeline Analysis, Kali Linux
