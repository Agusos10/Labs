# Directive Control: Deploying a Windows Logon Warning Banner via PowerShell

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=for-the-badge&logo=windows&logoColor=white)
**Windows Registry**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Added a legal "Authorized Use Only" banner that every user has to acknowledge before signing in, giving notice of the Acceptable Use Policy (AUP) and making consent to monitoring explicit.

## Environment
| Host | OS | Account |
|------|----|---------|
| PC10 | Windows Server 2019 | Jaime (LocalAdmin member), elevated PowerShell |

## Execution Methodology

### Phase 1: Write the banner to the registry
```powershell
$BannerText = "This computer system is the property of Structureality Inc. It is for authorized use only. ... By continuing to use this system, you indicate your awareness of and consent to these terms and conditions."

$Path = "HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System"
New-ItemProperty -Path $Path -Name "legalnoticecaption" -Value "Authorized Use Only" -PropertyType String -Force | Out-Null
New-ItemProperty -Path $Path -Name "legalnoticetext"    -Value $BannerText          -PropertyType String -Force | Out-Null
```
The banner text covers authorized use only, AUP acknowledgement, consequences of misuse (disciplinary, civil and criminal), consent to the terms, and a GDPR rights notice for EU users.

### Phase 2: Test the control
- Signed out and sent Ctrl+Alt+Delete. The **Authorized Use Only** banner was shown and had to be acknowledged with **OK** before the credential prompt appeared.


## Finding (RCA)
- **Symptom:** The `New-ItemProperty` commands returned no output, so nothing showed whether the banner was set.
- **Investigation:** `| Out-Null` hides the confirmation object by design, so the change had to be verified somewhere else.
- **Root Cause:** This is expected behavior, not a failure; the banner only renders at the next interactive logon.
- **Fix:** Verified that the `LegalNoticeCaption` and `LegalNoticeText` registry values existed, then signed out and confirmed the banner on the logon screen.

## Enterprise Remediation
- Deploy the banner by GPO (**Interactive logon: Message title / Message text for users attempting to log on**) rather than per-host registry edits.
- Have legal counsel approve the banner wording before deployment so it holds up legally and meets regulatory requirements.
- Apply matching banners to SSH, RDP and network device logins (`banner motd` / `banner login`) so notice is consistent on every access path.

## Lessons Learned
- A warning banner is a **directive** control: its goal is **compliance**, guiding users toward acceptable behavior and supporting enforcement.

## Skills & Technologies
Directive Controls, Acceptable Use Policy, Logon Banner, Windows Registry, PowerShell, Group Policy, Legal Notice, GDPR Awareness, Security Governance, Windows Server
