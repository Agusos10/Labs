# External Attack Surface Discovery: Nmap Scan of a Border Firewall

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
**Nmap**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Scanned the company's internet-facing border firewall from a simulated internet subnet to see which services and OS details an outside attacker can find.

## Environment
| Host | Network | IP | Role |
|------|---------|----|------|
| KALI | Simulated internet | — | Scanner (root) |
| Border firewall | Internet-facing interface | 203.0.113.1 | Target |

## Execution Methodology

### Phase 1: Discovery and enumeration scan
```bash
nmap 203.0.113.1 -F -sS -sV -O -Pn -oN border-scan.nmap
```
| Flag | Purpose |
|------|---------|
| `-F` | Top 100 ports |
| `-sS` | SYN (half-open) scan, the most reliable way to determine TCP port state |
| `-sV` | Service and version detection |
| `-O` | OS fingerprinting |
| `-Pn` | Skip host discovery; treat the target as up (firewalls often drop ping) |
| `-oN` | Save normal-format output for the report |

### Phase 2: Parse the results
```bash
grep open border-scan.nmap
grep OS border-scan.nmap
```

### Phase 3: Evaluate threat vectors
| Exposed service | Port | Risk |
|-----------------|------|------|
| SMTP | 25/tcp | Mail service reachable from the internet; a target if the service has a vulnerability |
| HTTP | 80/tcp | Web service exposed in cleartext |
| SSH | 22/tcp | Remote administration exposed to the internet, which needs business justification |
| OS fingerprint | — | Lets an attacker choose OS-specific exploits |


## Finding (RCA)
- **Symptom:** The border device answered on several service ports and returned an OS fingerprint to an anonymous external host.
- **Investigation:** Filtered `border-scan.nmap` for open ports and OS matches.
- **Root Cause:** Services, including SSH management, are published to the internet with no evidence of a business need, and the stack leaks OS details.
- **Fix:** Reduce the internet-facing footprint as described below.

## Enterprise Remediation
- Close SSH on the WAN interface; reach management only over VPN or a bastion host with MFA.
- Keep only business-required services exposed, harden them and patch them; prefer HTTPS over HTTP.
- Limit banner and OS fingerprint leakage (service banners, TCP/IP stack normalization where supported).
- Run recurring external scans (scheduled Nmap or an attack surface management tool) and compare the results against an approved port baseline.

## Lessons Learned
- `-Pn` matters against firewalls, which often drop ICMP; without it Nmap may wrongly report the host as down.
- Nmap flags are case-sensitive (`-sS` ≠ `-ss`).

## Skills & Technologies
Nmap, Port Scanning, SYN Scan, Service Enumeration, OS Fingerprinting, Attack Surface Analysis, External Reconnaissance, Kali Linux, Threat Vector Analysis, Firewall Hardening, Vulnerability Assessment
