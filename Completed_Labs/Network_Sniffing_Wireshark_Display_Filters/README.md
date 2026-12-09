# Network Sniffing: Packet Capture, Display Filters and Stream Reconstruction with Wireshark

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
**TCP/IP** · **HTTP** · **DNS**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Captured live traffic with Wireshark, isolated specific frames with display filters, and rebuilt a TCP and an HTTP conversation to read what a network sniffer exposes.

## Environment
| Host | OS | IP | Role |
|------|----|----|------|
| KALI | Kali Linux | 10.1.16.66 | Capture workstation (interface `eth0`) |
| `www.structureality.com` | Web server | 172.16.0.201 | Capture target (HTTP) |
| `dvwa.structureality.com` | Damn Vulnerable Web Application | Not recorded | Capture target for filter and stream exercises |

## Execution Methodology

### Phase 1: Capture and inspect frames
1. Started a capture on `eth0`, browsed to `www.structureality.com` in Firefox, then stopped the capture.
2. Walked the three panes: Packet List (one row per frame), Packet Details (protocol headers, with Wireshark's own annotations in `[ ]` and interpretations in `( )`) and Packet Bytes (hex plus ASCII).
3. Applied `http` to find the initial GET from `10.1.16.66` and read the web server address from it, then applied `dns` to confirm the name resolution traffic was captured.

Terminology confirmed by the lab: Ethernet carries **frames** (Layer 2), IP carries **packets** (Layer 3), TCP carries **segments** and UDP carries **datagrams** (Layer 4).

### Phase 2: Display filters
Started a second capture against `dvwa.structureality.com` and built each filter by typing, by drop-down completion or with **Analyze > Display Filter Expression**.

| Goal | Display filter | Result |
|------|----------------|--------|
| Frames sent to the Kali host | `ip.dst==10.1.16.66` | Inbound frames only |
| TTL below 128 | `ip.ttl<128` | Frames from hosts with a lower initial TTL (a different OS family or extra hops) |
| TTL below 128 plus ARP | `ip.ttl<128 or arp` | Both sets |
| Frames without the Kali address | `ip.addr!=10.1.16.66` | Possibly empty |
| TCP FIN set | `tcp.flags.fin == 1` | Connection teardown frames |
| FIN set, ACK clear | `tcp.flags.fin == 1 and tcp.flags.ack == 0` | Empty |
| FIN set, SYN clear | `tcp.flags.fin == 1 and tcp.flags.syn == 0` | Teardown frames |

The first FIN in the capture came from the Kali host (`10.1.16.66`).

### Phase 3: Follow streams
```text
tcp contains "dvwa.structureality.com"   # first frame of the DVWA conversation
```
1. **Analyze > Follow > TCP Stream** showed the conversation in chronological order, client in red and server in blue, but the payload was not readable.
2. Filtered on `http`, then **Analyze > Follow > HTTP Stream** decoded the same payload to plaintext.
3. Searched the stream for `vulnerable` and found the page line `Welcome to Damn Vulnerable Web Application!` on the **server** side (blue).

## Finding (RCA): Filters that return nothing
- **Symptom:** `ip.ttl<128 and arp` displayed no frames, and `tcp.flags.fin == 1 and tcp.flags.ack == 0` displayed none either.
- **Investigation:** Compared the header layout of ARP frames with IP frames, then compared the flag combinations seen in real TCP teardowns.
- **Root Cause:** ARP has no IP header, so no frame can match both an IP field and `arp`. A TCP FIN almost always travels with ACK set, so FIN without ACK is not normal traffic.
- **Fix:** Use `or` to combine protocols that cannot share a frame. Treat an empty result as information about the traffic, not as a broken filter.

## Finding (RCA): Same payload, two views
- **Symptom:** Follow TCP Stream showed unreadable data for the DVWA session.
- **Investigation:** Opened Follow HTTP Stream on the same conversation.
- **Root Cause:** The HTTP payload was compressed or encoded, and only the HTTP decoder in Wireshark rebuilds it. The session was plaintext HTTP, so the decoder could read it.
- **Fix:** Use Follow HTTP Stream for HTTP. If the session is HTTPS (TLS), HTTP Stream is not available and only the TCP stream remains, with an encrypted payload. A VPN or wireless encryption that hides the TCP headers removes even that.

## Enterprise Remediation
- Serve all web traffic over TLS (HTTPS with HSTS). Plaintext HTTP lets anyone on the path read the page content, form fields and credentials in a capture.
- Restrict who can run packet capture tools on servers and workstations. Remove Wireshark and `dumpcap` from hosts that do not need them, and alert on their execution.
- Segment the network and enable switch port security so a host cannot passively see another host's traffic. Add Dynamic ARP Inspection against ARP-based interception.
- Encrypt remote and administrative sessions end to end (SSH, RDP with NLA, IPSec) so a capture yields ciphertext.
- Document the display filters used in an investigation so another analyst can reproduce the result.

## Lessons Learned
- A display filter changes what is shown, not what was captured. Capture speed matters: a short capture window keeps the target request near the top of the list.
- `or` joins alternatives, `and` narrows. Protocol fields that cannot coexist in one frame need `or`.
- Reading plaintext HTTP in a capture takes two clicks, which is the clearest argument for encrypting internal web traffic.

## Skills & Technologies
Wireshark, Packet Capture, Network Sniffing, Display Filters, Follow TCP Stream, Follow HTTP Stream, TCP/IP, HTTP, DNS, ARP, TCP Flags, TTL Analysis, Protocol Analysis, Network Forensics, Incident Investigation, Kali Linux
