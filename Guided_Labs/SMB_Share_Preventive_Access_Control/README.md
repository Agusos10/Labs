# Preventive Control: Locking Down an Over-Permissioned SMB Share

![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=for-the-badge&logo=windows&logoColor=white)
**Active Directory** · **SMB / NTFS Permissions** · **Server Manager**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
An admin-only `TOOLS` share on domain controller DC10 was readable by standard users. Proved the exposure, removed it with a preventive access control, and verified that admins kept access.

## Environment
| Host | IP | Role |
|------|----|------|
| DC10 | 10.1.16.1 | Domain controller hosting the `\\10.1.16.1\TOOLS` share (domain: Structureality) |
| PC10 | — | Domain workstation used to test access |

| Account | Group membership | Expected access |
|---------|------------------|-----------------|
| Sam | Domain Users | **None** |
| Jaime | LocalAdmin | Allowed |

## Execution Methodology

### Phase 1: Reproduce the unwanted activity
- Signed in to PC10 as **Sam** (non-admin) and browsed to `\\10.1.16.1\TOOLS`. The share contents were visible, which is a policy violation.

### Phase 2: Audit the ACL
- Server Manager → File and Storage Services → Shares → `TOOLS` → Properties → Permissions → **Customize permissions**.
- `Domain Admins` and `LocalAdmin` were correctly granted access, but **`Users` (Domain Users)** had **inherited** Read from the parent folder.

### Phase 3: Implement the preventive control
- **Disabled inheritance** and converted the inherited permissions to explicit entries.
- Removed both `structureality\Users` entries and the `Everyone` group from the ACL.
- Left non-admins with the Windows default **implicit deny** instead of adding an explicit Deny.

### Phase 4: Test the control
| Test | Result |
|------|--------|
| Sam → `\\10.1.16.1\TOOLS` | Network Error, access blocked ✅ |
| Jaime (LocalAdmin) → `\\10.1.16.1\TOOLS` | Access granted ✅ |


## Finding (RCA)
- **Symptom:** A non-admin domain user could browse an admin-only share.
- **Investigation:** Reviewed the share's advanced permissions; the `Users` group appeared as an inherited entry.
- **Root Cause:** Permission **inheritance** from the parent folder gave Domain Users Read access the share was never meant to have.
- **Fix:** Broke inheritance, removed `Users` and `Everyone`, and relied on the implicit deny. Retested with both a standard and an admin account.

## Enterprise Remediation
- Grant share and NTFS access to role-based security groups only (least privilege); never to `Everyone` or `Domain Users` on admin resources.
- Use implicit deny, not explicit Deny ACEs on broad groups. Admins are also members of `Domain Users` and `Everyone`, so an explicit Deny would lock them out too.
- Run periodic access reviews of sensitive shares (for example `Get-SmbShareAccess`, `Get-Acl`) and compare them against the configuration baseline.
- Report violations to the security team with remediation recommendations, as required by policy.

## Lessons Learned
- Inherited permissions are easy to miss; always check where an ACE comes from, not just what it grants.
- File permissions are a **technical** control whose function is **preventive**.

## Skills & Technologies
Access Control, Least Privilege, NTFS Permissions, SMB Share Permissions, Permission Inheritance, Implicit Deny, Active Directory, Windows Server, Server Manager, Preventive Controls, Security Control Testing
