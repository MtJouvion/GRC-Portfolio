# Sample Risk Register

**Organization:** Acme Corp (fictitious, for portfolio purposes)
**Assessment Date:** [Date]
**Methodology:** Risk Score = Likelihood (1–5) × Impact (1–5). Rating: Low = 1–6, Medium = 7–14, High = 15–25.

| Risk ID | Description | Category | Likelihood | Impact | Score | Rating | Existing Controls | Mitigation / Action | Owner | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| R-001 | Phishing email leads to credential compromise of a standard user account | Social Engineering | 4 | 3 | 12 | Medium | Email filtering, security awareness training | Enforce MFA org-wide; run quarterly phishing simulations | Security Team | In Progress |
| R-002 | Third-party vendor with data access lacks a current SOC 2 report | Third-Party / Vendor | 3 | 4 | 12 | Medium | Annual vendor questionnaire | Require current SOC 2 Type II before contract renewal; add to vendor risk tiering | GRC/Vendor Mgmt | Open |
| R-003 | Terminated employee's access not revoked within SLA | Access Management | 2 | 4 | 8 | Medium | Manual offboarding checklist | Automate deprovisioning via HRIS-IAM integration | IT/IAM | Open |
| R-004 | Misconfigured cloud storage bucket permits public read access | Cloud Configuration | 2 | 5 | 10 | Medium | Manual configuration review | Implement automated cloud security posture management (CSPM) scanning | Cloud Engineering | Open |
| R-005 | Critical vulnerability unpatched beyond internal SLA on internet-facing system | Patch Management | 3 | 5 | 15 | High | Monthly patch cycle | Reduce SLA for critical/internet-facing assets to 72 hours; add automated compliance dashboard | IT Operations | In Progress |
| R-006 | Lack of encryption for sensitive data at rest on legacy file server | Data Protection | 2 | 4 | 8 | Medium | None identified | Enable disk-level encryption; migrate to approved storage platform | IT Infrastructure | Open |

## Notes
This register is illustrative. In a live GRC program, entries would be sourced from vulnerability scans, audit findings, incident history, vendor assessments, and business impact analyses, and reviewed on a recurring cadence (e.g., quarterly) with the risk committee.
