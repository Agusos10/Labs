# Host Hardening with Windows Defender Firewall Rules

![Windows Server](https://img.shields.io/badge/Windows_Server_2019-0078D6?style=for-the-badge&logo=windows&logoColor=white)
**Windows Defender Firewall with Advanced Security** · **ICMP** · **SMB**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Hardened a Windows host to meet two policy requirements using firewall rules: block ICMP echo (ping) responses on the domain controller, and stop a client from hosting file shares. Tested before and after each change.

## Environment
| Host | OS | Role |
|------|----|------|
| PC10 | Windows Server 2019 | Client (already blocks inbound ICMP) |
| DC10 | Windows Server 2019 | Domain controller (out of compliance) |

## Execution Methodology

### Phase 1: Block ICMP on DC10
| Test | Before | After |
|------|--------|-------|
| `ping DC10` from PC10 | 4 replies (non-compliant) | Request timed out ✅ |
| `ping PC10` from DC10 | Request timed out (already hardened) | — |

- Windows Defender Firewall with Advanced Security → Inbound Rules.
- Set **File and Printer Sharing (Echo Request - ICMPv4-In)** and **(ICMPv6-In)** to **Block the connection** for all profiles.

### Phase 2: Block client-hosted file shares on PC10
| Test | Before | After |
|------|--------|-------|
| `\\PC10` LABFILES share from DC10 | Share accessible (`contains-nothing` folder visible) | Network Error ✅ |

- On PC10: shared `C:\LABFILES`, confirmed access from DC10.
- Set **File and Printer Sharing (SMB-In)** rules for **Domain** and **Private** profiles to **Enabled + Block the connection**.


## Finding (RCA)
- **Symptom:** DC10 answered pings and PC10 served SMB shares, both against the hardening policy.
- **Investigation:** Reviewed inbound rules; multiple allow rules existed for ICMP and SMB across profiles.
- **Root Cause:** Simply disabling one allow rule is insufficient when several allow rules exist; access remains through the others.
- **Fix:** Used explicit **Block the connection** rules. A deny overrides any number of allows, which reliably stops the traffic across all matching profiles.

## Enterprise Remediation
- Prefer explicit **block/deny** rules for hardening; a deny beats any allow, so it is deterministic where multiple allows exist.
- **Export the firewall policy before changes** (Import/Export Policy) so a bad change can be rolled back; avoid "Restore defaults".
- Deploy firewall rules centrally by **GPO** for consistency, not host-by-host.
- Apply rules to every relevant **profile** (Domain/Private/Public); a rule missing from a profile leaves a gap.
- Test from a second host before and after; a rule that "looks right" is not proof it blocks.

## Lessons Learned
- With many overlapping allow rules, disabling one does nothing; an explicit deny is the dependable control.
- Firewall rules are profile-scoped, so the same traffic can be blocked on Domain but open on Private unless both are set.

## Skills & Technologies
Host Firewall, Windows Defender Firewall, System Hardening, Inbound Rules, ICMP, SMB, Explicit Deny, Rule Precedence, Firewall Profiles, Group Policy, Policy Backup, Windows Server 2019
