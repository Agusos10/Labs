# Cloud Security with AWS IAM: Least-Privilege Access for EC2

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Amazon EC2](https://img.shields.io/badge/Amazon_EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white)
![IAM](https://img.shields.io/badge/AWS_IAM-DD344C?style=for-the-badge&logo=amazoniam&logoColor=white)
**JSON Policies** · **Tag-Based Access Control**

> Guided hands-on cloud project (NextWork AWS Beginners Challenge), completed Nov 2026. Built in a personal AWS Free Tier account.

## Scenario & Objective
Acting as a DevOps engineer, scaled compute with EC2 and onboarded an intern with least-privilege access: the intern can manage the **development** instance but is blocked from **production**, enforced by a tag-conditioned IAM policy.

## Architecture
| Resource | Name / Value | Purpose |
|----------|--------------|---------|
| EC2 instance (prod) | `nextwork-prod-*`, tag `Env=production` | Live environment, off-limits to intern |
| EC2 instance (dev) | `nextwork-dev-*`, tag `Env=development` | Intern's sandbox |
| IAM policy | `NextWorkDevEnvironmentPolicy` | Tag-scoped permissions |
| IAM user group | `nextwork-dev-group` | Carries the policy for all interns |
| IAM user | `nextwork-dev-*` | The intern's console login |
| Account alias | `nextwork-alias-*` | Friendly sign-in URL |

## Execution Methodology

### Phase 1: Launch EC2 instances
- Launched two Free-Tier EC2 instances, tagged `Env=production` and `Env=development`, to separate live and test workloads.
- Tags are the hook the IAM policy keys off of, so access can follow the environment, not individual instance IDs.

### Phase 2: Author the IAM policy (JSON)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "ec2:*", "Resource": "*",
      "Condition": { "StringEquals": { "ec2:ResourceTag/Env": "development" } } },
    { "Effect": "Allow", "Action": "ec2:Describe*", "Resource": "*" },
    { "Effect": "Deny",  "Action": ["ec2:DeleteTags", "ec2:CreateTags"], "Resource": "*" }
  ]
}
```
- **Allow** all EC2 actions **only** on resources tagged `Env=development`.
- **Allow** `ec2:Describe*` broadly (the console needs read access to list instances).
- **Deny** tag create/delete everywhere, so the intern cannot relabel a prod box as dev to escape the boundary.

### Phase 3: Account alias and identities
- Created an **account alias** for a human-friendly sign-in URL (`https://<alias>.signin.aws.amazon.com/console/`).
- Created `nextwork-dev-group`, attached `NextWorkDevEnvironmentPolicy`, then created the intern **IAM user** and added it to the group (permissions managed at the group, not per user).

### Phase 4: Test the intern's access
- Signed in as the intern user and confirmed scoped access: actions on the **dev** instance succeed; the same actions on the **prod** instance are denied.

| Target instance | Start/Stop as intern |
|-----------------|----------------------|
| `Env=development` | Allowed ✅ |
| `Env=production` | Denied ❌ |

## Finding (RCA)
- **Symptom:** The IAM policy description was rejected on save.
- **Investigation:** The console flagged an invalid character; the description contained an apostrophe (`'`).
- **Root Cause:** AWS IAM policy descriptions reject certain characters, including the apostrophe.
- **Fix:** Removed the apostrophe, after which the policy saved successfully.

## Enterprise Remediation / Best Practices
- Use **tag-based (ABAC) policies** so access scales with environment labels instead of hardcoded resource IDs.
- Keep the explicit **Deny on tag mutation** — without it, tag conditions are trivially bypassed by re-tagging.
- Manage permissions through **groups**, not individual users, for consistency as the team grows.
- In production, require **new password at first sign-in** and enforce **MFA** (this lab unchecked that only for learning).
- Prefer **SSH key pairs** for real instances (this lab skipped them for scope); never leave management-only access unplanned.
- Apply least privilege everywhere; grant `Describe*` read access deliberately since the console depends on it.

## Lessons Learned
- `Deny` always wins over `Allow` in IAM, which is what makes the tag-mutation deny an effective guardrail.
- Tagging is not just organization/cost — it is an access-control primitive when paired with policy conditions.
- A tag-scoped allow is only as strong as the controls preventing tags from being changed.

## Skills & Technologies
AWS, IAM, EC2, Least Privilege, Attribute-Based Access Control, Tag-Based Policies, JSON Policy Authoring, IAM Users & Groups, Account Alias, Cloud Security, Identity and Access Management, AWS Free Tier
