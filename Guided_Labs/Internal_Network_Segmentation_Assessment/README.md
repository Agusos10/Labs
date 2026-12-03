# Internal Attack Surface: Segmentation Gap and End-of-Life Server Discovery

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server_2016-0078D6?style=for-the-badge&logo=windows&logoColor=white)
**Nmap**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Simulated an insider threat by scanning a legacy server in the Server subnet from the Client subnet. The scan showed missing network segmentation and an end-of-life operating system.

## Environment
| Host | Network | IP | Role |
|------|---------|----|------|
| KALI | vLAN_CLIENTS | DHCP-assigned | Scanner, simulating an internal user |
| Legacy server | Server subnet | 10.1.16.2 | Target (Windows Server 2016) |

## Execution Methodology

### Phase 1: Move to the client subnet
```bash
dhclient -r && dhclient
ip a s eth0
```

### Phase 2: Scan across subnets
```bash
nmap 10.1.16.2 -F -sS -sV -O -oN server-scan.nmap
grep open server-scan.nmap
grep OS server-scan.nmap
```

### Phase 3: Evaluate threat vectors
- **Many open service ports** were reachable, with version banners, from a standard client subnet, which means no firewall sits between Clients and Servers.
- **OS: Windows Server 2016.** Mainstream support ended Jan 11, 2022; security updates end Jan 12, 2027 (EOSL).


## Finding (RCA)
- **Symptom:** The lab's validation check reported *"Kali is not connected to the Client network"* after switching networks.
- **Investigation:** Checked `ip a s eth0`; the interface had to be on `vLAN_CLIENTS` and the DHCP lease renewed before the address came from the client range.
- **Root Cause:** The virtual NIC assignment and the DHCP lease have to change together; changing the NIC without renewing the lease leaves the host on its old subnet.
- **Fix:** Confirmed the NIC was on vLAN_CLIENTS, ran `dhclient -r && dhclient`, confirmed the client-subnet IP, then ran the scan.

## Enterprise Remediation
- **Segment Clients from Servers** with an internal firewall: allow only required ports from defined source groups (default deny).
- Audit every open service on the server, disable what has no business need, and move remaining protocols to encrypted versions even internally.
- Plan to **replace or upgrade Windows Server 2016** before EOSL (Jan 12, 2027); until then apply compensating controls (stricter ACLs, extra monitoring).
- Treat insiders as a real threat vector; apply Zero Trust principles to east-west traffic.

## Lessons Learned
- Seeing full service and version banners from a client host is direct evidence of a missing segmentation boundary.
- Lifecycle status (EOL vs. EOSL) belongs in the risk assessment next to open ports.

## Skills & Technologies
Nmap, Network Segmentation, Insider Threat, East-West Traffic, Service Enumeration, OS Fingerprinting, End-of-Life Systems, Windows Server 2016, Kali Linux, Zero Trust, Attack Surface Analysis
