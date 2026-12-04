# Secure Remote Access: Windows RDP and Linux SSH

![Windows Server](https://img.shields.io/badge/Windows_Server_2019-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
**RDP** · **OpenSSH** · **PuTTY**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Configured and tested two remote-access methods: Windows Remote Desktop between two servers, and SSH from Windows to Linux using both a GUI client (PuTTY) and the CLI.

## Environment
| Host | OS | IP | Role |
|------|----|----|------|
| PC10 | Windows Server 2019 | 10.1.24.101 | RDP target / SSH client |
| DC10 | Windows Server 2019 | — | RDP client |
| KALI | Kali Linux | 10.1.16.66 | SSH server |

## Execution Methodology

### Phase 1: Enable and use RDP
- On PC10: System → Remote settings → **Allow remote connections**, then added user **Rene** to the Remote Desktop Users group.
- From DC10: Remote Desktop Connection → `PC10` → signed in as Rene. Confirmed the remote host (`ipconfig` → 10.1.24.101) and disconnected.

### Phase 2: Verify the SSH service on Kali
```bash
apt list openssh-server                                   # [installed, automatic]
cat /etc/ssh/sshd_config | grep PasswordAuthentication    # "#PasswordAuthentication yes" (commented -> default yes)
systemctl status ssh                                       # Active: active (running); listening 0.0.0.0:22
ip a s eth0                                                # 10.1.16.66
```

### Phase 3: SSH from Windows (GUI then CLI)
```text
PuTTY -> Host 10.1.16.66, Port 22 -> accept host key -> login root -> mkdir remote -> exit
```
```cmd
ssh root@10.1.16.66            :: accept host key on first connect
touch ~/.hushlogin            :: suppress the login banner
ssh root@10.1.16.66            :: banner now suppressed
```


## Finding (RCA)
- **Symptom:** `grep PasswordAuthentication` returned a line starting with `#`, suggesting password auth was not set.
- **Investigation:** The leading `#` means the directive is commented out, so the explicit setting is inactive.
- **Root Cause:** OpenSSH **defaults to accepting password authentication** when no auth method is explicitly configured, so password login still works despite the commented line.
- **Fix:** To actually control it, uncomment the directive and set `PasswordAuthentication no`, then configure key-based auth before restarting `sshd`.

## Enterprise Remediation
- Prefer **SSH key-based authentication** (or certificates) and set `PasswordAuthentication no`; disable direct root login (`PermitRootLogin no`).
- Put RDP and SSH behind a VPN or bastion host; never expose 3389/22 to the internet. Enforce MFA and Network Level Authentication (NLA) for RDP.
- Grant remote access by least-privilege groups (Remote Desktop Users), not broad membership; log and monitor sessions.
- Always verify the SSH host key on first connect to prevent man-in-the-middle attacks.

## Lessons Learned
- A commented config line is not an active setting, but OpenSSH's defaults can still permit the behavior; confirm effective config, not just the file.
- `~/.hushlogin` suppresses the SSH welcome banner for the user.

## Skills & Technologies
Remote Access, RDP, SSH, OpenSSH, PuTTY, sshd_config, Key-Based Authentication, Bastion Host, Least Privilege, Windows Server 2019, Kali Linux, Secure Infrastructure
