# Security Baselines: Policy Templates, CIS Benchmarks, and SCAP Checklists

![CIS](https://img.shields.io/badge/CIS_Benchmarks-1D3A5F?style=for-the-badge&logo=cisco&logoColor=white)
**SANS** · **NIST National Checklist Program** · **SCAP**

> Guided research lab, completed in a CompTIA Security+ lab environment.

## Scenario & Objective
Researched where authoritative security baselines come from: evaluated SANS policy templates, CIS configuration benchmarks, and the NIST National Checklist Program for SCAP-compatible baselines, to inform building and scoping Structureality's own standards.

## Execution Methodology

### Phase 1: Evaluate policy templates (SANS)
- Reviewed `sans.org/information-security-policy/`, filtered by **Application** category.
- Examined the **Artificial Intelligence Acceptable Use Standard** as an example of a template to tailor to the organization.

### Phase 2: Access configuration benchmarks (CIS)
- Reviewed `cisecurity.org/cis-benchmarks/`, which groups benchmarks by **Cloud Providers, Desktop Software, Operating Systems, Server Software**.
- Drilled into **Operating Systems → Microsoft Windows Server**; CIS Benchmarks are community-consensus secure-configuration guides.
- Note: CIS requires contact info to download the PDF; not submitted (no need to share personal data for research).

### Phase 3: Determine SCAP checklist availability (NIST NCP)
- Searched `ncp.nist.gov/repository` with **Target = Microsoft Windows Server 2022** and **Tool Compatibility = SCAP 1.3**.
- Confirmed a non-commercial, SCAP-validated checklist is published, which a SCAP tool can use to automatically assess a system against the baseline.

| Source | Provides | Use |
|--------|----------|-----|
| SANS | Policy templates | Written governance to tailor |
| CIS Benchmarks | Config guides | Hardening settings per platform |
| NIST NCP / SCAP | Automatable checklists | Machine-verified compliance |


## Finding (RCA)
- **Symptom:** The organization lacks policies and hardened baselines in several areas.
- **Investigation:** Found reputable, free sources (SANS policies, CIS benchmarks, NIST SCAP checklists) covering the gaps.
- **Root Cause:** No internal standards existed; building them from scratch is slower and less defensible than starting from consensus baselines.
- **Fix:** Adopt vetted templates/benchmarks and **tailor and scope** them to Structureality's risk profile rather than applying them verbatim.

## Enterprise Remediation
- Base hardening standards on CIS Benchmarks or DISA STIGs; document every deviation with a business justification.
- Automate compliance checks with **SCAP** content so drift is measured continuously, not audited once a year.
- Keep written policies (SANS-derived) and technical baselines (CIS/SCAP) in sync and version-controlled under security governance.
- Re-baseline when OS versions or regulatory requirements change.

## Lessons Learned
- A third-party baseline is a starting point, not a drop-in config; it must be scoped to the organization's needs.
- Policy (what/why), benchmark (how), and SCAP checklist (verify) are three layers that work together.

## Skills & Technologies
Security Baselines, Security Governance, Policy Templates, SANS, CIS Benchmarks, DISA STIG, SCAP, NIST National Checklist Program, Configuration Management, Compliance, System Hardening
