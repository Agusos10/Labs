# Security Automation: Threat-Feed Firewall Blocking and Malware Removal

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
**iptables** · **cron**

## Scenario & Objective
As a security team member at Structureality Inc., turned two threat intelligence feeds into scheduled protections: firewall block rules for malicious IP ranges, and removal of files that match known-bad hashes.

## Environment
| Host | OS | Role |
|------|----|------|
| KALI | Kali Linux | Runs the feeds, firewall rules, scripts and schedules |

## Execution Methodology

### Phase 1: Block malicious IP ranges
1. Viewed the IP feed and added one rule by hand:
```bash
curl 127.0.0.1/evil_IP.feed
iptables -A INPUT -s 5.134.128.0/19 -j DROP
iptables -S
```
2. Ran the `ip_block.sh` script, which adds a DROP rule for every range in the feed. It produced a duplicate of the manual rule, and repeat runs produced more.
3. Added a de-duplication step as the last line:
```bash
#!/bin/bash

# Retrieve IP addresses with CIDR notation
IPS=($(curl -s 127.0.0.1/evil_IP.feed | grep -oE "([0-9]{1,3}\.){3}[0-9]{1,3}(/[0-9]{1,2})?"))

# Add a drop rule for each range
for IP in "${IPS[@]}"
do
    iptables -A INPUT -s $IP -j DROP
    echo "IP address range drop rule for $IP added to iptables"
done

iptables-save | awk '!seen[$0]++' | iptables-restore
```
4. Updated the feed with `./update_feed.sh`, re-ran the script and confirmed with `iptables -S` that new ranges were added without duplicates.
5. Scheduled it for 1 AM daily:
```bash
echo "0 1 * * * /bin/bash /root/ip_block.sh" | crontab -
```

### Phase 2: Remove files by hash and name
1. Viewed the hash feed (`curl 127.0.0.1/mal_hash.feed`) and reviewed `remove-malware.sh`, which deletes a file only when both its name and hash match the feed.
2. Narrowed the search from `/` to `/usr/share` to keep the test short:
```bash
done <<< "$(find /usr/share -name "$filename" -type f -print 2>/dev/null)"
```
3. Ran the script. `nc.exe` and `klogger.exe`, both potentially unwanted programs, were gone from `/usr/share/windows-resources/binaries/`.
4. Scheduled it for 2 AM daily:
```bash
echo "0 2 * * * /bin/bash /root/remove-malware.sh" | crontab -
```

## Finding (RCA): Duplicate firewall rules
- **Symptom:** `iptables -S` listed the same address range more than once.
- **Investigation:** Compared the rule list after the manual rule and after each script run.
- **Root Cause:** `iptables -A` appends a rule even when an identical one exists.
- **Fix:** Passed `iptables-save` through `awk` to drop repeated lines, then restored the rule set.

## Enterprise Remediation
- **Keep both cron jobs:** `echo ... | crontab -` replaces the whole crontab, so the second command removes the 1 AM job. Append instead:
```bash
(crontab -l; echo "0 2 * * * /bin/bash /root/remove-malware.sh") | crontab -
```
- Check before adding (`iptables -C ... || iptables -A ...`) or use an `ipset`; de-duplicating saved rules as text can also drop repeated `COMMIT` lines when several tables are loaded.
- Block outbound traffic too (`OUTPUT` chain), and remove ranges that leave the feed.
- Persist rules across reboots.
- Validate feed contents and fetch over HTTPS, since a poisoned feed can block or delete legitimate assets.
- Quarantine matched files instead of deleting them, and log every action.

## Lessons Learned
- A hash match avoids deleting a clean file that shares a name, but misses a renamed malicious file.
- Automation needs a test of the schedule itself, not only of the script.

## Skills & Technologies
Security Automation, Bash Scripting, Threat Intelligence Feeds, Indicators of Compromise, iptables, Linux Firewall, cron, File Hashing, Malware Removal, Regular Expressions, Kali Linux
