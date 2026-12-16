<div align="center">

# 🛡️ Security Labs Portfolio

**Hands-on security engineering, documented like real work.**<br>
Cloud · Detection & SOC · Forensics · Offensive · Hardening · Identity

![Labs](https://img.shields.io/badge/Labs-37-0A66C2?style=for-the-badge)
![Case Reports](https://img.shields.io/badge/IR_Case_Reports-4-B91C1C?style=for-the-badge)
![Domains](https://img.shields.io/badge/Domains-8-6D28D9?style=for-the-badge)

[☁️ Cloud](#cloud) · [📡 Detection & SOC](#detection) · [🔬 Forensics](#forensics) · [🎯 Attack Surface](#attack-surface) · [⚔️ Offensive](#offensive) · [🧱 Hardening](#hardening) · [🔑 Identity](#identity) · [🔐 Crypto](#crypto) · [🗂️ Case Reports](#cases) · [🧰 By Tool](#by-tool)

</div>

---

## 🧭 Start Here by Role

| If you're hiring for… | Start with |
|---|---|
| **SOC Analyst** | [Wazuh Detection](./Completed_Labs/Wazuh_Logon_Attack_And_Log_Clearing_Detection) · [Insider RCA](./Completed_Labs/Root_Cause_Analysis_Insider_Audit_Tampering) · [Windows Event Forwarding](./Completed_Labs/Centralized_Logging_Windows_Event_Forwarding) · [IR Case Reports](#cases) |
| **Cloud Security** | [AWS IAM Least Privilege](./Completed_Labs/AWS_IAM_Cloud_Security) · [AWS KMS Encryption](./Completed_Labs/AWS_KMS_DynamoDB_Encryption) |
| **Systems / Security Admin** | [AD Group Policy](./Completed_Labs/Active_Directory_Group_Policy_Management) · [Firewall Hardening](./Completed_Labs/Windows_Defender_Firewall_Hardening) · [Gap Analysis](./Completed_Labs/Windows_Server_2019_Gap_Analysis) · [Backup & VSS](./Completed_Labs/Windows_Backup_And_Volume_Shadow_Copy) |
| **Pentest / Red Team** | [SQL Injection](./Completed_Labs/SQL_Injection_Exploitation_And_Log_Investigation) · [Spear Phishing](./Completed_Labs/Spear_Phishing_Payload_Social_Engineering_Toolkit) · [Meterpreter Post-Exploitation](./Completed_Labs/Reverse_Shell_Post_Exploitation_Meterpreter) · [External Nmap Scan](./Completed_Labs/External_Attack_Surface_Nmap_Scan) |

---

<a id="cloud"></a>
## ☁️ Cloud Security

| Lab | What it shows | Stack |
|---|---|---|
| [AWS IAM: Least-Privilege Access for EC2](./Completed_Labs/AWS_IAM_Cloud_Security) | Tag-conditioned IAM policy lets an intern manage dev EC2 but blocks production. | AWS IAM, EC2 |
| [AWS KMS: Customer-Managed Key for DynamoDB](./Completed_Labs/AWS_KMS_DynamoDB_Encryption) | Full DynamoDB access is denied `kms:Decrypt` until the key policy names the user. | AWS KMS, DynamoDB, IAM |

<a id="detection"></a>
## 📡 Detection, Logging & SOC

| Lab | What it shows | Stack |
|---|---|---|
| [Wazuh: Logon Attacks and Log Clearing](./Completed_Labs/Wazuh_Logon_Attack_And_Log_Clearing_Detection) | Simulated password guessing and log clearing on a DC, traced in Wazuh, caught a misattributed ATT&CK technique. | Wazuh, MITRE ATT&CK |
| [Root Cause Analysis: Insider Audit Tampering](./Completed_Labs/Root_Cause_Analysis_Insider_Audit_Tampering) | Followed a Wazuh alert through phishing, a rogue proxy and a PCAP to an insider capturing admin creds. | Wazuh, Wireshark, Event Viewer |
| [Centralized Logging with Windows Event Forwarding](./Completed_Labs/Centralized_Logging_Windows_Event_Forwarding) | Collector-initiated WEF over WinRM, wired with GPO, firewall rules and a subscription. | WEF, WinRM, Group Policy |
| [Auditing File Deletions](./Completed_Labs/Windows_File_Deletion_Auditing) | Object access auditing so every folder deletion logs the user and object. | Windows Auditing |
| [DNS Filtering and Threat-Feed Automation](./Completed_Labs/DNS_Filtering_Threat_Feed_Automation) | Found a beaconing IoC in DNS, then automated a threat-feed blocklist. | DNS, Threat Intel |
| [Network Sniffing with Wireshark](./Completed_Labs/Network_Sniffing_Wireshark_Display_Filters) | Display filters and TCP/HTTP stream rebuilds expose plaintext traffic. | Wireshark |
| [Malware Triage: Joe Sandbox and VirusTotal](./Completed_Labs/Malware_Analysis_Joe_Sandbox_VirusTotal) | Sandbox ATT&CK reports, plus URL and hash lookups that avoid uploading confidential files. | Joe Sandbox, VirusTotal |
| [Threat-Feed Automation with Bash](./Completed_Labs/Threat_Feed_Automation_Bash_IPTables) | Scheduled scripts that block bad IP ranges and remove files matching known-bad hashes. | Bash, iptables, cron |
| [Incident Response Playbook: High CPU](./Completed_Labs/Incident_Response_Playbook_High_CPU) | SOAR offline: found, killed, hashed and quarantined a rogue process by hand. | PowerShell, MetaDefender, Samba |

<a id="forensics"></a>
## 🔬 Forensics, Recovery & Data Lifecycle

| Lab | What it shows | Stack |
|---|---|---|
| [Digital Forensics: Drive Image Recovery](./Completed_Labs/Digital_Forensics_Drive_Image_Recovery) | Hidden partition, deleted files and a damaged file system recovered from raw images. | Sleuth Kit, TestDisk |
| [Drive Sanitization: Delete vs. Shred vs. Overwrite](./Completed_Labs/Drive_Sanitization_Data_Destruction) | Recovery attempts after each method show which ones actually destroy data. | Linux, Data Recovery |
| [Backup and Volume Shadow Copy](./Completed_Labs/Windows_Backup_And_Volume_Shadow_Copy) | Windows Server Backup restore plus VSS rollback of a modified file. | Windows Server Backup, VSS |
| [File Integrity Self-Healing in PowerShell](./Completed_Labs/File_Integrity_Corrective_Control_PowerShell) | SHA-256 corrective control detects tampering and restores the known-good file. | PowerShell, SHA-256 |

<a id="attack-surface"></a>
## 🎯 Attack Surface & Vulnerability Management

| Lab | What it shows | Stack |
|---|---|---|
| [Credentialed Scan with Greenbone](./Completed_Labs/Credentialed_Vulnerability_Scan_Greenbone) | Credentialed scan of legacy Server 2016, triaged by severity, CVE and CVSS. | Greenbone / OpenVAS |
| [External Attack Surface: Border Firewall](./Completed_Labs/External_Attack_Surface_Nmap_Scan) | What an internet attacker sees on the edge firewall. | Nmap |
| [Guest Network: Exposed Firewall Management](./Completed_Labs/Guest_Network_Attack_Surface_Scan) | Guest Wi-Fi could reach the firewall's management interface. | Nmap |
| [Internal Segmentation Gap and EOL Server](./Completed_Labs/Internal_Network_Segmentation_Assessment) | Insider scan across subnets found missing segmentation and an end-of-life OS. | Nmap |

<a id="offensive"></a>
## ⚔️ Offensive Security

| Lab | What it shows | Stack |
|---|---|---|
| [SQL Injection and Apache Log Investigation](./Completed_Labs/SQL_Injection_Exploitation_And_Log_Investigation) | Dumped a database via SQLi, then traced the attack in the Apache access log. | SQLi, Apache Logs |
| [Spear Phishing with SET](./Completed_Labs/Spear_Phishing_Payload_Social_Engineering_Toolkit) | Authorized payload build, hosting and spoofed delivery to a simulated employee. | SET, msfvenom |
| [Meterpreter Post-Exploitation](./Completed_Labs/Reverse_Shell_Post_Exploitation_Meterpreter) | Controlled the phished host and mapped the attacker's privilege context. | Metasploit |
| [Password Attacks and Domain Policy Hardening](./Completed_Labs/Password_Attacks_And_Domain_Policy_Hardening) | Spraying, dictionary and brute force, then a NIST 800-63B-informed lockout policy. | AD, NIST 800-63B |
| [Hashing, Salting and Password Cracking](./Completed_Labs/Hashing_Salting_Password_Cracking) | Hash-based integrity checks and how salting raises cracking cost. | John the Ripper |

<a id="hardening"></a>
## 🧱 Hardening & Baselines

| Lab | What it shows | Stack |
|---|---|---|
| [Windows Defender Firewall Hardening](./Completed_Labs/Windows_Defender_Firewall_Hardening) | Blocked ICMP on the DC and file sharing on a client, tested before and after. | Windows Firewall |
| [System Hardening: Drivers, Services, Hosts](./Completed_Labs/System_Hardening_Drivers_Services_Hosts) | Removed what isn't needed and updated what is, on Windows and Linux. | Windows, Linux |
| [Windows Server 2019 Gap Analysis](./Completed_Labs/Windows_Server_2019_Gap_Analysis) | Live config compared against Microsoft's security baseline. | Policy Analyzer |
| [Security Baselines: SANS, CIS, SCAP](./Completed_Labs/Security_Baselines_Policies_Benchmarks) | Where authoritative baselines come from and how to scope your own. | CIS, NIST NCP |
| [Logon Warning Banner via PowerShell](./Completed_Labs/Windows_Logon_Warning_Banner) | "Authorized Use Only" banner making AUP consent explicit. | PowerShell |
| [Windows Containers: Docker Hardening](./Completed_Labs/Windows_Containers_Docker_Security) | Inspected container isolation and hardened before production. | Docker, PowerShell |
| [AppLocker: Path and Hash Deny Rules](./Completed_Labs/AppLocker_Application_Deny_Rules) | Blocked Registry Editor by path and Firefox by file hash, then verified both. | AppLocker, Group Policy |

<a id="identity"></a>
## 🔑 Identity & Access Control

| Lab | What it shows | Stack |
|---|---|---|
| [Active Directory Group Policy](./Completed_Labs/Active_Directory_Group_Policy_Management) | OU, linked GPO, lockout policy, managed folder and logon scripts. | AD, Group Policy |
| [Linux, NTFS and Share Permissions](./Completed_Labs/Managing_File_Share_Permissions) | Least privilege across Linux perms, NTFS, Effective Access and SMB shares. | Linux, NTFS, SMB |
| [Locking Down an Over-Permissioned SMB Share](./Completed_Labs/SMB_Share_Preventive_Access_Control) | Admin-only share readable by users, fixed without breaking admin access. | SMB, NTFS |
| [Secure Remote Access: RDP and SSH](./Completed_Labs/Remote_Access_RDP_SSH) | RDP between servers and SSH to Linux via PuTTY and CLI. | RDP, SSH |

<a id="crypto"></a>
## 🔐 Cryptography & Secure Channels

| Lab | What it shows | Stack |
|---|---|---|
| [EFS Encryption and Data Recovery Agent](./Completed_Labs/EFS_Encryption_Data_Recovery_Agent) | A DRA restores EFS files after key loss; a password reset can't. | EFS, PKI |
| [IPsec VPN Verified with Wireshark](./Completed_Labs/IPsec_VPN_Tunnel_Wireshark_Verification) | Transport-mode IPsec encrypts in-scope traffic, out-of-scope stays cleartext. | IPsec, Wireshark |

---

<a id="cases"></a>
## 🗂️ Incident Case Reports

Full BLUF-style incident reports.

| Case | Title | Track |
|---|---|---|
| [IR-2026-001](./01-alert-triage-and-siem/ir-2026-001-wazuh-password-guessing) | Domain Administrator Password Guessing and Log Clearing | Alert Triage & SIEM |
| [IR-2026-002](./04-dfir-endpoint-forensics/ir-2026-002-drive-image-recovery) | Hidden Partition, Deleted Files and Damaged Drive Image | DFIR & Endpoint Forensics |
| [IR-2026-003](./01-alert-triage-and-siem/ir-2026-003-insider-audit-policy-tampering) | Insider Credential Capture and Audit Policy Tampering on a DC | Alert Triage & SIEM |
| [IR-2026-004](./01-alert-triage-and-siem/ir-2026-004-high-cpu-playbook) | High CPU Consumption by an Unexpected Process While SOAR Was Offline | Alert Triage & SIEM |

<a id="by-tool"></a>
## 🧰 Find by Tool

- **AWS:** [IAM](./Completed_Labs/AWS_IAM_Cloud_Security) · [KMS](./Completed_Labs/AWS_KMS_DynamoDB_Encryption)
- **Wazuh:** [Logon Attacks](./Completed_Labs/Wazuh_Logon_Attack_And_Log_Clearing_Detection) · [Insider RCA](./Completed_Labs/Root_Cause_Analysis_Insider_Audit_Tampering)
- **Wireshark:** [Sniffing](./Completed_Labs/Network_Sniffing_Wireshark_Display_Filters) · [IPsec VPN](./Completed_Labs/IPsec_VPN_Tunnel_Wireshark_Verification) · [Insider RCA](./Completed_Labs/Root_Cause_Analysis_Insider_Audit_Tampering)
- **Nmap:** [External](./Completed_Labs/External_Attack_Surface_Nmap_Scan) · [Guest Network](./Completed_Labs/Guest_Network_Attack_Surface_Scan) · [Internal](./Completed_Labs/Internal_Network_Segmentation_Assessment)
- **Metasploit / SET:** [Spear Phishing](./Completed_Labs/Spear_Phishing_Payload_Social_Engineering_Toolkit) · [Meterpreter](./Completed_Labs/Reverse_Shell_Post_Exploitation_Meterpreter)
- **PowerShell:** [File Integrity](./Completed_Labs/File_Integrity_Corrective_Control_PowerShell) · [Logon Banner](./Completed_Labs/Windows_Logon_Warning_Banner) · [Containers](./Completed_Labs/Windows_Containers_Docker_Security) · [IR Playbook](./Completed_Labs/Incident_Response_Playbook_High_CPU) · [AppLocker](./Completed_Labs/AppLocker_Application_Deny_Rules)
- **Group Policy:** [AD GPO](./Completed_Labs/Active_Directory_Group_Policy_Management) · [Event Forwarding](./Completed_Labs/Centralized_Logging_Windows_Event_Forwarding) · [AppLocker](./Completed_Labs/AppLocker_Application_Deny_Rules)
- **Forensics (Sleuth Kit / TestDisk):** [Drive Image Recovery](./Completed_Labs/Digital_Forensics_Drive_Image_Recovery)
- **Greenbone / OpenVAS:** [Credentialed Scan](./Completed_Labs/Credentialed_Vulnerability_Scan_Greenbone)
- **John the Ripper:** [Hashing & Cracking](./Completed_Labs/Hashing_Salting_Password_Cracking)

---

<details>
<summary><b>📁 Repository structure & documentation standard</b></summary>

```
Labs/
├── Completed_Labs/              # Lab write-ups
│   └── <Lab_Name>/README.md     # Objective · methodology · RCA · remediation
├── 01-alert-triage-and-siem/    # IR case reports (SIEM investigations)
└── 04-dfir-endpoint-forensics/  # IR case reports (forensics)
```

- Technical, active-voice write-ups with no filler.
- Troubleshooting documented as *Symptom → Investigation → Root Cause → Fix*.
- Offensive labs include enterprise remediation.
- Screenshots and configs are sanitized: no credentials, keys or real internal addresses.

</details>

## 🛠️ Skills & Technologies

AWS (IAM, KMS, EC2, DynamoDB), Wazuh, SIEM, Windows Event Forwarding, Wireshark, Nmap, Greenbone/OpenVAS, Metasploit, Social-Engineering Toolkit, SQL Injection, John the Ripper, The Sleuth Kit, Digital Forensics, Incident Response, Root Cause Analysis, MITRE ATT&CK, Malware Analysis, Joe Sandbox, VirusTotal, Active Directory, Group Policy, PowerShell, Windows Server, Linux, Docker, IPsec, EFS, NTFS/SMB Permissions, CIS Benchmarks, NIST SP 800-63B, Security Baselines, System Hardening, Least Privilege, Incident Response Playbooks, SOAR, MetaDefender, Samba, Evidence Quarantine, Bash Scripting, Security Automation, iptables, cron, Indicators of Compromise, Application Control, AppLocker
