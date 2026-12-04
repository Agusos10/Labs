# Windows Server 2019 Gap Analysis with Microsoft Policy Analyzer

![Windows Server](https://img.shields.io/badge/Windows_Server_2019-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
**Microsoft Security Compliance Toolkit** · **Policy Analyzer**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Compared a Windows Server 2019 host's live security configuration against Microsoft's official security baseline to find drift from the intended hardened state.

## Environment
| Host | OS | Version / Build | Role |
|------|----|-----------------|------|
| PC10 | Windows Server 2019 | 1809 (OS Build 17763.4377) | Target of the gap analysis |

## Execution Methodology

### Phase 1: Identify the OS build
- Ran `winver` to confirm version **1809 / build 17763**. The baseline template has to match this build, so this step decides which baseline file is valid.

### Phase 2: Stage the toolkit
Copied the Security Compliance Toolkit files from the lab media and extracted them in an elevated PowerShell session:
```powershell
copy D:\* C:\LABFILES
cd C:\LABFILES
Expand-Archive -Path PolicyAnalyzer.zip
Expand-Archive -Path "Windows 10 Version 1809 and Windows Server 2019 Security Baseline.zip"
C:\LABFILES\PolicyAnalyzer\PolicyAnalyzer_40\PolicyAnalyzer.exe
```

### Phase 3: Review the baseline
- Loaded the `Documentation` rule-set folder from the baseline package into Policy Analyzer.
- Ran **View / Compare** on `MSFT-Win10-v1809-RS5-WS2019-FINAL` to read the template's expected values.

### Phase 4: Compare to effective state (the gap analysis)
- Ran **Compare to Effective State** against the live OS. Policy Analyzer highlighted every mismatched setting in yellow.

| Policy setting | Baseline (template) | Effective state (PC10) | Result |
|----------------|--------------------|------------------------|--------|
| `LockoutBadCount` | 10 | 0 (lockout disabled) | Non-compliant |
| `MinimumPasswordLength` | 14 | 7 | Non-compliant |

**Verdict:** PC10 is **not compliant** with the Microsoft baseline.


## Finding (RCA)
- **Symptom:** Policy Analyzer flagged many settings in yellow when compared with the baseline.
- **Investigation:** Filtered to the account-policy rows; `LockoutBadCount` = 0 and `MinimumPasswordLength` = 7.
- **Root Cause:** The host runs default or weakened account policies instead of the hardened baseline. With a lockout threshold of 0, accounts never lock, so unlimited password guessing is possible.
- **Fix:** Apply the baseline's account policies (see below), then rerun Compare to Effective State to confirm the gap is closed.

## Enterprise Remediation
- Import the baseline GPOs from the Security Compliance Toolkit into Group Policy and link them to the server OU instead of editing hosts one by one.
- Set the account lockout threshold to 10 and the minimum password length to 14 (or the organization's approved values).
- Tailor the template before enforcing it: a third-party baseline reflects general best practice, not the organization's risk profile or business needs.
- Schedule recurring gap analyses (Policy Analyzer or equivalent) to catch configuration drift after changes.

## Lessons Learned
- The baseline has to match the exact OS version and build; comparing against the wrong template gives false results.
- Policy Analyzer's action buttons only render fully when the window is maximized or the VM resolution is raised.

## Skills & Technologies
Gap Analysis, Security Baselines, Configuration Management, Microsoft Security Compliance Toolkit, Policy Analyzer, Windows Server 2019, PowerShell, Account Lockout Policy, Password Policy, Compliance Auditing, System Hardening
