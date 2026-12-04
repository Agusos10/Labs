# DNS Filtering and Threat-Feed Blocklist Automation

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server_2019-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
**Event Viewer (DNS Client logging)** · **nslookup / dig** · **cron**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Investigated suspicious outbound DNS activity to find a beaconing Indicator of Compromise, then automated a threat-feed-driven DNS blocklist and performed authoritative DNS reconnaissance.

## Environment
| Host | OS | Role |
|------|----|------|
| PC10 | Windows Server 2019 | Client where DNS logging and threat hunting were performed |
| KALI | Debian (Kali) | Host for the blocklist automation script |

## Execution Methodology

### Phase 1: Threat hunt in DNS Client logs
- Enabled the **DNS Client Events → Operational** log in Event Viewer (disabled by default), then generated sample traffic to hunt through.
- Filtered the log to **Event ID 3010** (the initial DNS query event) and reviewed each queried FQDN, ignoring internal `*.ad.structureality.com` names that never leave the network.
- Identified the malicious FQDN `badsite.ru` and used **Find** on `type 1` (A-record) queries to measure cadence.

**Symptom → Investigation → Root Cause → Fix**
- **Symptom:** The ISP reported suspicious outbound communication originating from the internal network.
- **Investigation:** Enabled DNS Client Operational logging, filtered Event ID 3010, and timed the repeated `type 1` queries to `badsite.ru`.
- **Root Cause:** A local process was **beaconing** to `badsite.ru` roughly every 5 seconds — a command-and-control (C2) pattern. The **Details → System → Execution ProcessID** field tied each query to the offending PID.
- **Fix:** Identified the process for termination/removal and flagged the FQDN for DNS filtering so future resolution is blocked.

### Phase 2: Automate threat-feed DNS filtering (Kali)
- Pulled the simulated threat-intel feed of malicious FQDNs with `curl 127.0.0.1/bad_DNS.feed` (it included `badsite.ru`).
- Wrote `block-DNS.sh` to fetch the feed and sinkhole every FQDN to loopback in `/etc/hosts`, with a built-in dedupe pass:

```bash
#!/bin/bash
echo '  ' >> /etc/hosts
echo '## Bad DNS' >> /etc/hosts
curl -s 127.0.0.1/bad_DNS.feed | while read fqdn; do
    echo "127.0.0.1 $fqdn" >> /etc/hosts
done
awk '!x[$0]++' /etc/hosts > /tmp/hosts
mv /tmp/hosts /etc/hosts
```

- Made it executable (`chmod +x`), ran it, and verified the new `## Bad DNS` block in `/etc/hosts`.
- Tested with `ping reallybadsite.com -c 4`: the name resolved to the loopback address and returned no echo replies — blocking confirmed.
- Scheduled a daily refresh with cron: `echo "0 3 * * * /bin/bash /root/block-DNS.sh" | crontab -`.

### Phase 3: DNS reconnaissance with nslookup and dig
- Used **nslookup** in interactive mode: checked the default `server`, pulled A, then switched record types — `set type=SOA` to find the primary authoritative server (`armando.ns.cloudflare.com`) and the abuse contact, then `server <authoritative IP>` to query it directly (dropping the "Non-authoritative answer" caveat), and enumerated `NS`, `MX`, and `CNAME` records.
- Repeated the same enumeration with **dig** (`dig -t SOA/A/MX/NS/CNAME`, `@<authoritative server>`), which captures output cleanly for a written report.

## Enterprise Remediation
- **Move filtering off the host:** per-host `/etc/hosts` edits only protect one machine. Enforce blocklists at the resolver with a **DNS sinkhole / Response Policy Zone (RPZ)** or a Protective DNS service so every endpoint is covered from one place.
- **Detect beaconing centrally:** forward DNS logs to a SIEM and alert on periodic queries to rare/newly-seen FQDNs and on DGA-style patterns, rather than hunting by hand.
- **Contain the host:** identify and remove the beaconing process, and block egress to known-bad destinations at the firewall.
- **Operationalize the feed:** integrate the threat-intel feed into the resolver's automation with change logging, instead of appending to a flat file.

## Skills & Technologies
DNS Security, Threat Hunting, Indicators of Compromise, Beaconing / C2 Detection, Windows Event Viewer, DNS Client Logging (Event ID 3010), DNS Filtering / Sinkholing, /etc/hosts, Bash Scripting, cron Automation, Threat Intelligence Feeds, nslookup, dig, DNS Reconnaissance, SOA / NS / MX / CNAME Records
