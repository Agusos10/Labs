# Centralized Logging with Windows Event Forwarding (WEF)

![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
**Windows Event Collector / Forwarding** · **Group Policy (WinRM)** · **Windows Defender Firewall**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Configured collector-initiated centralized logging so a domain controller pulls Windows event logs from a member server over WinRM, wiring up Group Policy, firewall rules, group membership, and an Event Viewer subscription.

## Environment
| Host | OS | Role |
|------|----|------|
| DC10 | Windows Server 2019 | Collector (pulls and stores forwarded events) |
| MS10 | Windows Server 2016 | Source (forwards its event logs) |

## Execution Methodology

### Phase 1: Open the WinRM listener via Group Policy
- Edited the `cc-domain-default` GPO with PowerShell to set the WinRM Service **`IPv4Filter`** registry value to `*`, then forced a refresh with `gpupdate /force`.
- The default empty `IPv4Filter` behaves as **deny-all**; `*` allows the listener to accept requests from any address so the collector can reach the source.

### Phase 2: Enable the collector (DC10)
- Ran `wecutil qc` to configure and enable the **Windows Event Collector** service (set to Delay-Start).

### Phase 3: Prepare the source (MS10)
- Restarted MS10 so the GPO-pushed WinRM setting took effect.
- Opened the required firewall groups with PowerShell on the Domain profile:
  - `Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True -Profile Domain`
  - `Set-NetFirewallRule -DisplayGroup "Remote Event Monitor" -Enabled True -Profile Domain`
- Confirmed WinRM with `winrm quickconfig`.
- Added the **collector's computer account** (`DC10`) to the source's local **Event Log Readers** group so it is authorized to read the logs, then restarted MS10 to apply.

### Phase 4: Create the subscription (DC10)
- In Event Viewer → **Subscriptions** → **Create Subscription**, named it `Logs from MS10`, destination **Forwarded Events**, type **Collector Initiated** (collector pulls from source).
- Added `MS10` as the source computer and ran **Test** → *Connectivity test succeeded*.
- Set the query filter: last 24 hours, all five event levels, across the Application, Security, Setup, System, and Forwarded Events logs.
- Verified **Runtime Status = Active** and watched records populate the **Forwarded Events** log on the collector.

**Symptom → Investigation → Root Cause → Fix**
- **Symptom:** The collector could not pull events from the source until configuration was complete.
- **Investigation:** Checked the WinRM listener, firewall, and the collector's read authorization on the source.
- **Root Cause:** The WinRM `IPv4Filter` defaulted to deny-all and the collector's computer account lacked log-read rights on the source.
- **Fix:** Set `IPv4Filter=*` via GPO (plus a restart to enforce it), opened the remote event-log firewall groups, and added `DC10` to the source's **Event Log Readers** group — after which the subscription's connectivity test succeeded.

## Enterprise Remediation
- **Prefer source-initiated (push) subscriptions at scale:** endpoints push to the collector, which is easier to manage across many hosts and network segments and can be configured centrally by GPO.
- **Tighten WinRM:** scope `IPv4Filter` to the collector's address/subnet instead of `*`, and use WinRM over HTTPS (5986) with certificate authentication rather than cleartext.
- **Forward to a SIEM, not just a single collector,** so logs are correlated, retained, and alerted on — and survive loss of any one host.
- **Least privilege:** keep **Event Log Readers** membership limited to the collector accounts that genuinely need it.

## Skills & Technologies
Centralized Logging, Windows Event Forwarding (WEF), Windows Event Collector, WinRM, Group Policy, Set-NetFirewallRule, Windows Defender Firewall, Event Viewer Subscriptions, Collector-Initiated Subscription, Event Log Readers, Log Management, SIEM Concepts, PowerShell
