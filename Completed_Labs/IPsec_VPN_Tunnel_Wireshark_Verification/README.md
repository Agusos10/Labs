# IPSec VPN Tunneling and Encryption Verification with Wireshark

![Windows Server](https://img.shields.io/badge/Windows_Server_2019-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
**IPSec** · **Local Security Policy** · **ISAKMP / ESP**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Built host-to-host IPSec transport-mode policies between two Windows servers, then used Wireshark to prove that in-scope traffic became encrypted while out-of-scope traffic stayed in cleartext.

## Environment
| Host | OS | IP | IPSec policy |
|------|----|----|--------------|
| PC10 | Windows Server 2019 | 10.1.24.101 | "attempt" — negotiate, **allow fallback** to cleartext |
| PC20 | Windows Server 2019 | 10.1.24.102 | "required" — negotiate, **no fallback** |
| Gateway | — | 10.1.24.254 | Router |

## Execution Methodology

### Phase 1: Baseline connectivity
`ping 10.1.24.102`, `ping 10.1.24.254`, `curl http://dvwa.structureality.com` (200 OK) from both hosts.

### Phase 2: Define IPSec policies (Local Security Policy → IP Security Policies)
- **PC10 — "attempt":** filter = any↔any (mirrored), action **Negotiate security**, Integrity + encryption, **allow unsecured fallback**, preshared key `Password!Password!`.
- **PC20 — "required":** same filter, action **Negotiate security**, Integrity + encryption, **do not allow unsecured communications**, same preshared key.
- IPSec security methods: **permit**, **block**, **negotiate**. This lab uses negotiate with differing fallback settings.

### Phase 3: Capture before vs after
- **Before assigning policies:** Wireshark showed HTTP in cleartext (200 OK) and plaintext ICMP echo request/reply between PC10 and PC20.
- **After assigning both policies:** repeated the pings and web visit, then filtered:

| Filter | Result after IPSec |
|--------|--------------------|
| `icmp and icmp.type!=3` | PC10↔PC20 ICMP **gone** from cleartext view (now tunneled) |
| `http` | DVWA traffic still cleartext (not in IPSec scope path) |
| `isakmp and (ip.addr==10.1.24.101 and ip.addr==10.1.24.102)` | ISAKMP packets → key negotiation occurring |
| `esp and (ip.addr==10.1.24.101 and ip.addr==10.1.24.102)` | **ESP** packets → encrypted tunnel established |


## Finding (RCA)
- **Symptom:** After enabling IPSec, the PC10↔PC20 pings still succeeded but no longer appeared as readable ICMP in Wireshark.
- **Investigation:** Filtered for ISAKMP and ESP; both were present between the two hosts.
- **Root Cause:** IPSec encrypts at the network layer (OSI L3); ICMP is encapsulated inside ESP, so Wireshark can see the packets but not their contents.
- **Fix:** Confirmed encryption by the presence of ISAKMP (key exchange) and ESP (encrypted payload) rather than by trying to read the inner packets.

## Enterprise Remediation
- In production, do **not** allow fallback to cleartext on sensitive paths; require IPSec and scope it to the IPs that need it.
- Replace preshared keys with certificate-based authentication for IKE; PSKs are weak and hard to rotate.
- Plan filter lists and policies before rollout; mis-scoped "any↔any" policies can break unrelated traffic.
- Pair encryption with monitoring: seeing ESP/ISAKMP is how operators confirm tunnels are actually up.

## Lessons Learned
- Encryption at L3 means you can still capture the packets but not the payload; ESP presence, not readable contents, is the proof of a working tunnel.
- A one-sided or mis-scoped policy plus "allow fallback" can silently send data in cleartext, which is why both endpoints must agree.

## Skills & Technologies
IPSec, VPN, Transport Mode, ISAKMP, ESP, Preshared Keys, Wireshark, Packet Analysis, Display Filters, Local Security Policy, Encryption in Transit, Windows Server 2019, Network Security
