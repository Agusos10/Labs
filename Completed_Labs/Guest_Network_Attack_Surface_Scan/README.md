# Guest Network Threat Vectors: Exposed Firewall Management Interface

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
**Nmap** · **DHCP**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Placed an attacker workstation on the visitor (guest) network to check whether guests can reach company infrastructure, and found the firewall's management interface exposed.

## Environment
| Host | Network | IP | Role |
|------|---------|----|------|
| KALI | vGUEST | DHCP-assigned | Scanner, simulating a guest user |
| Guest gateway / firewall | vGUEST | 192.168.16.254 | Target |

## Execution Methodology

### Phase 1: Move to the guest network
```bash
dhclient -r && dhclient   # release the internet-subnet lease, request a guest lease
ip a s eth0               # confirm the new guest-subnet address
```

### Phase 2: Scan the guest gateway
```bash
nmap 192.168.16.254 -F -sS -sV -O -oN guest-scan.nmap
grep open guest-scan.nmap
grep OS guest-scan.nmap
```

### Phase 3: Evaluate threat vectors
| Port | Service identified | Assessment |
|------|--------------------|------------|
| 80/tcp | Firewall web management | ❌ Should not be reachable from guest |
| 443/tcp | Firewall web management | ❌ Should not be reachable from guest |
| 8000/tcp | Firewall web management | ❌ Should not be reachable from guest |


## Finding (RCA)
- **Symptom:** A guest-network host could reach the company firewall on ports 80, 443 and 8000.
- **Investigation:** Service detection (`-sV`) identified all three ports as the firewall's own management service.
- **Root Cause:** The management plane listens on the guest-facing interface; there is no rule limiting admin access to a management network.
- **Fix:** Bind firewall management to a dedicated management VLAN or interface and block it from guest and user segments.

## Enterprise Remediation
- Isolate the guest network: internet-only egress (allow DNS 53 and web 80/443 outbound), deny all RFC 1918 internal ranges.
- Limit firewall admin GUI/SSH to a management VLAN or jump host with MFA.
- Turn on client isolation on guest Wi-Fi so visitors cannot reach each other.
- Re-scan from the guest segment after every firewall change to validate the policy.

## Lessons Learned
- Threats are not only external: a badly isolated guest network is a ready entry point for anyone in the lobby.
- Renewing the DHCP lease after changing the virtual NIC is required; otherwise the host keeps its old-subnet address.

## Skills & Technologies
Nmap, Network Segmentation, Guest Network Security, Firewall Management Plane, Service Enumeration, OS Fingerprinting, DHCP, Kali Linux, Attack Surface Analysis, VLAN Isolation
