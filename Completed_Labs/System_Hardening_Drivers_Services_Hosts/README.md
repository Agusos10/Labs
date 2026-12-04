# System Hardening: Device Drivers, Unneeded Services, and Hosts File

![Windows Server](https://img.shields.io/badge/Windows_Server_2016-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
**Device Manager** · **Roles and Features** · **/etc/hosts**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Applied the core hardening principle — remove what isn't needed, update what is — across drivers, software/services, and name resolution on Windows and Linux hosts.

## Environment
| Host | OS | Role |
|------|----|------|
| MS10 | Windows Server 2016 | Driver and software/service hardening |
| KALI | Debian/Kali Linux | `/etc/hosts` name-resolution control |

## Execution Methodology

### Phase 1: Manage device drivers (MS10)
- Device Manager: scanned for hardware changes, **updated** the Microsoft Virtual DVD-ROM driver, **disabled/enabled** it (a troubleshooting step), then **uninstalled/reinstalled** it.
- Key point: **Uninstall** keeps a device gone across reboot/rescan **only if** no real device backs the driver, which is how a maliciously planted driver is removed permanently.

### Phase 2: Remove unneeded software and services (MS10)
- **Programs and Features** → uninstalled **CPUID** (unused app).
- **Remove Roles and Features** → removed the insecure **FTP** service.
- To add a feature/service back, the **Add Roles and Features Wizard** is the tool.

### Phase 3: Control name resolution via /etc/hosts (KALI)
```bash
wget juiceshop.local              # baseline: resolves via existing hosts entry
cat /etc/hosts                    # syntax: [IP address]  [FQDN]
nano /etc/hosts                   # set 203.0.113.249 juiceshop.local (false IP)
wget juiceshop.local              # access blocked -> hosts file overrides DNS
nano /etc/hosts                   # set 203.0.113.228 juiceshop.local (functional but wrong site)
wget juiceshop.local              # downloads index.html from the redirected server
```

| hosts entry | Effect |
|-------------|--------|
| False/dead IP (or 127.0.0.1) | **Blocks** the FQDN |
| Functional wrong IP | **Redirects** to a different working site |
| Correct IP | Normal resolution |


## Finding (RCA)
- **Symptom:** A device/driver (or planted driver) needs to be gone for good, and `juiceshop.local` resolved despite DNS.
- **Investigation:** Uninstalling a driver with no backing hardware prevents auto-reinstall; `cat /etc/hosts` showed a static entry taking precedence over DNS.
- **Root Cause:** Windows auto-reinstalls drivers for present hardware; the local hosts file is consulted **before** DNS, so any entry overrides the real record.
- **Fix:** Uninstall unneeded drivers/software/services to shrink the attack surface; use `/etc/hosts` deliberately to force or block resolution (both a hardening tool and, if abused, an attacker's redirection trick).

## Enterprise Remediation
- Standardize a hardening baseline: disable/remove unused drivers, roles, features and services (replace FTP with SFTP/FTPS); re-apply after every build.
- Treat hardening as **iterative** (update → remove → repeat), not a one-pass checklist.
- Monitor the hosts file for tampering (FIM); malware uses it to block AV/update domains or redirect users to phishing/malicious sites.
- Prefer managed DNS with controls (RPZ/sinkholing) over per-host hosts edits at scale.

## Lessons Learned
- An uninstalled driver stays gone only when no hardware is present to trigger auto-reinstall, which is exactly how to remove a planted driver.
- The hosts file always wins over DNS, making it both a legitimate control and a classic malware persistence/redirection vector.

## Skills & Technologies
System Hardening, Attack Surface Reduction, Device Manager, Driver Management, Roles and Features, Service Removal, FTP/Insecure Protocols, /etc/hosts, Name Resolution, DNS, File Integrity Monitoring, Windows Server 2016, Kali Linux
