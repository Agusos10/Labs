# Labs

Documented IT and security lab write-ups: completed certification labs and custom home lab builds. Each lab follows the same structure: objective, execution methodology, enterprise remediation.

## Completed Labs

| Lab | Focus |
|---|---|
| [Cloud Security with AWS IAM: Least-Privilege Access for EC2](./Completed_Labs/Nextwork_AWS_IAM_Cloud_Security) | Acting as a DevOps engineer, scaled compute with EC2 and onboarded an intern with least-privilege access: the intern can manage the **development** instance but is blocked from **production**, enforced by a tag-conditioned IAM policy. |
| [Encryption at Rest with AWS KMS: Customer-Managed Key for DynamoDB](./Completed_Labs/Nextwork_AWS_KMS_DynamoDB_Encryption) | Encrypted a DynamoDB table with a customer-managed KMS key and showed that a user with full DynamoDB access is denied `kms:Decrypt` until the key policy names them as a key user. |
| [Active Directory Group Policy: OUs, GPOs, and Logon Scripts](./Completed_Labs/Active_Directory_Group_Policy_Management) | Used Active Directory Group Policy to enforce security configuration on a sales division: built an OU, linked a GPO, pushed an account-lockout policy and a managed folder, verified application, and deployed logon/logoff scripts. |
| [Centralized Logging with Windows Event Forwarding (WEF)](./Completed_Labs/Centralized_Logging_Windows_Event_Forwarding) | Configured collector-initiated centralized logging so a domain controller pulls Windows event logs from a member server over WinRM, wiring up Group Policy, firewall rules, group membership, and an Event Viewer subscription. |
| [Credentialed Vulnerability Scanning with Greenbone (OpenVAS/GVM)](./Completed_Labs/Credentialed_Vulnerability_Scan_Greenbone) | Ran a credentialed vulnerability scan against a legacy Windows Server 2016 host with Greenbone Security Assistant (formerly OpenVAS) and interpreted the results by severity, CVE and CVSS to drive remediation. |
| [DNS Filtering and Threat-Feed Blocklist Automation](./Completed_Labs/DNS_Filtering_Threat_Feed_Automation) | Investigated suspicious outbound DNS activity to find a beaconing Indicator of Compromise, then automated a threat-feed-driven DNS blocklist and performed authoritative DNS reconnaissance. |
| [Drive Sanitization: Deletion vs. Shred vs. Full Overwrite](./Completed_Labs/Drive_Sanitization_Data_Destruction) | Demonstrated why deletion and formatting do not destroy data, and which methods actually do, by attempting recovery after each sanitization technique. |
| [EFS File Encryption and Data Recovery Agent (DRA)](./Completed_Labs/EFS_Encryption_Data_Recovery_Agent) | Protected individual files with Windows EFS and proved that a pre-configured Data Recovery Agent can restore access after a user loses their EFS key, while a password reset cannot. |
| [External Attack Surface Discovery: Nmap Scan of a Border Firewall](./Completed_Labs/External_Attack_Surface_Nmap_Scan) | Scanned the company's internet-facing border firewall from a simulated internet subnet to see which services and OS details an outside attacker can find. |
| [Corrective Control: Hash-Based File Integrity Self-Healing in PowerShell](./Completed_Labs/File_Integrity_Corrective_Control_PowerShell) | Tested Windows' built-in corrective control for misbehaving code, then built a custom corrective control that detects unauthorized file changes with SHA-256 hashes and restores the file to its known-good state. |
| [Guest Network Threat Vectors: Exposed Firewall Management Interface](./Completed_Labs/Guest_Network_Attack_Surface_Scan) | Placed an attacker workstation on the visitor (guest) network to check whether guests can reach company infrastructure, and found the firewall's management interface exposed. |
| [Hashing, Salting, and Password Cracking with John the Ripper](./Completed_Labs/Hashing_Salting_Password_Cracking) | Used hashing to verify file integrity, checked a suspicious binary against a threat-intel service by hash, and demonstrated how salting raises the cost of brute-force password cracking by orders of magnitude. |
| [IPSec VPN Tunneling and Encryption Verification with Wireshark](./Completed_Labs/IPsec_VPN_Tunnel_Wireshark_Verification) | Built host-to-host IPSec transport-mode policies between two Windows servers, then used Wireshark to prove that in-scope traffic became encrypted while out-of-scope traffic stayed in cleartext. |
| [Internal Attack Surface: Segmentation Gap and End-of-Life Server Discovery](./Completed_Labs/Internal_Network_Segmentation_Assessment) | Simulated an insider threat by scanning a legacy server in the Server subnet from the Client subnet. The scan showed missing network segmentation and an end-of-life operating system. |
| [Managing Linux, NTFS, and Share Permissions](./Completed_Labs/Managing_File_Share_Permissions) | Applied least-privilege access control across platforms: fixed over-permissive Linux file permissions, managed Windows NTFS permissions, read Effective Access, and set SMB share permissions. |
| [Password Attacks and Domain Policy Hardening](./Completed_Labs/Password_Attacks_And_Domain_Policy_Hardening) | After a wave of account breaches, demonstrated three password attacks (spraying, dictionary, brute force) to show how weak passwords fall, then hardened the domain password and lockout policy against them, informed by NIST SP 800-63B. |
| [Secure Remote Access: Windows RDP and Linux SSH](./Completed_Labs/Remote_Access_RDP_SSH) | Configured and tested two remote-access methods: Windows Remote Desktop between two servers, and SSH from Windows to Linux using both a GUI client (PuTTY) and the CLI. |
| [Post-Exploitation: Controlling a Victim over a Meterpreter Reverse Shell](./Completed_Labs/Reverse_Shell_Post_Exploitation_Meterpreter) | After the phishing target ran the payload, used the resulting Meterpreter session to interact with the compromised host and establish the attacker's access and privilege context. |
| [Preventive Control: Locking Down an Over-Permissioned SMB Share](./Completed_Labs/SMB_Share_Preventive_Access_Control) | An admin-only `TOOLS` share on domain controller DC10 was readable by standard users. Proved the exposure, removed it with a preventive access control, and verified that admins kept access. |
| [SQL Injection: Exploitation and Apache Log Investigation](./Completed_Labs/SQL_Injection_Exploitation_And_Log_Investigation) | Exploited SQL injection against a deliberately vulnerable web app to extract the database contents, then switched to the defender role and traced the attack through the Apache access log to identify the Indicators of Compromise. |
| [Security Baselines: Policy Templates, CIS Benchmarks, and SCAP Checklists](./Completed_Labs/Security_Baselines_Policies_Benchmarks) | Researched where authoritative security baselines come from: evaluated SANS policy templates, CIS configuration benchmarks, and the NIST National Checklist Program for SCAP-compatible baselines, to inform building and scoping Structureality's own standards. |
| [Spear Phishing Simulation: Payload Delivery with the Social-Engineering Toolkit](./Completed_Labs/Spear_Phishing_Payload_Social_Engineering_Toolkit) | Built an authorized spear-phishing attack chain against a simulated employee: generate a reverse-shell payload, host it, and send a spoofed email that lures the target into running it. The point is to understand the attacker workflow so it can be defended against. |
| [System Hardening: Device Drivers, Unneeded Services, and Hosts File](./Completed_Labs/System_Hardening_Drivers_Services_Hosts) | Applied the core hardening principle — remove what isn't needed, update what is — across drivers, software/services, and name resolution on Windows and Linux hosts. |
| [Backup and Recovery: Windows Server Backup and Volume Shadow Copy](./Completed_Labs/Windows_Backup_And_Volume_Shadow_Copy) | Built data resilience on a Windows host: provisioned backup media, ran a Windows Server Backup, restored from it, and used Volume Shadow Copy Service (VSS) to roll a modified file back to a previous version. |
| [Windows Containers: Docker Management and Container Hardening](./Completed_Labs/Windows_Containers_Docker_Security) | Managed Windows Server containers with Docker and PowerShell, inspected each container's isolated OS, users, groups and networking, and applied security best practices before a container would reach production. |
| [Host Hardening with Windows Defender Firewall Rules](./Completed_Labs/Windows_Defender_Firewall_Hardening) | Hardened a Windows host to meet two policy requirements using firewall rules: block ICMP echo (ping) responses on the domain controller, and stop a client from hosting file shares. Tested before and after each change. |
| [Detective Control: Auditing File Deletions with Windows Object Access Auditing](./Completed_Labs/Windows_File_Deletion_Auditing) | Folder deletions on a Windows Server 2019 host were leaving no trace. Configured object access auditing so every deletion produces a Security log record that names the user and the object. |
| [Directive Control: Deploying a Windows Logon Warning Banner via PowerShell](./Completed_Labs/Windows_Logon_Warning_Banner) | Added a legal "Authorized Use Only" banner that every user has to acknowledge before signing in, giving notice of the Acceptable Use Policy (AUP) and making consent to monitoring explicit. |
| [Windows Server 2019 Gap Analysis with Microsoft Policy Analyzer](./Completed_Labs/Windows_Server_2019_Gap_Analysis) | Compared a Windows Server 2019 host's live security configuration against Microsoft's official security baseline to find drift from the intended hardened state. |
| [Incident Detection with Wazuh: Logon Attacks and Log Clearing](./Completed_Labs/Wazuh_Logon_Attack_And_Log_Clearing_Detection) | Simulated password guessing, admin share access and log clearing against a domain controller, traced each in Wazuh, and caught a misattributed ATT&CK technique. |
| [Digital Forensics: Hidden Partitions, Deleted Files and Damaged Drive Images](./Completed_Labs/Digital_Forensics_Drive_Image_Recovery) | Analyzed raw drive images with The Sleuth Kit and TestDisk to find a hidden partition, recover deleted files and regain access to a damaged file system. |
| [Network Sniffing: Packet Capture, Display Filters and Stream Reconstruction with Wireshark](./Completed_Labs/Network_Sniffing_Wireshark_Display_Filters) | Captured live traffic with Wireshark, isolated frames with display filters, and rebuilt a TCP and an HTTP conversation to show what a network sniffer exposes in plaintext traffic. |
| [Root Cause Analysis: From a Wazuh Audit-Policy Alert to an Insider Credential Capture](./Completed_Labs/Root_Cause_Analysis_Insider_Audit_Tampering) | Traced a Wazuh alert about removed audit policies on a domain controller through Event Viewer, a phishing email, a rogue proxy, firewall logs and a packet capture to the insider who captured a plaintext administrator login. |

## Repository Structure

```
Labs/
├── Completed_Labs/         # Certification and course labs (WGU, CompTIA, Hack The Box)
│   └── <Lab_Name>/
│       ├── README.md
│       ├── CHANGELOG.md
│       └── assets/       # Diagrams and sanitized screenshots (when applicable)
```

## Documentation Standard

- Technical, active-voice write-ups with no filler.
- Troubleshooting documented as *Symptom -> Investigation -> Root Cause -> Fix*.
- Offensive security labs include enterprise remediation steps.
- Screenshots and configs are sanitized: no credentials, keys, or real internal addresses.

## Skills & Technologies

Security Baselines, Gap Analysis, Configuration Management, Group Policy, Windows Server, PowerShell, Compliance Auditing, Hardening
