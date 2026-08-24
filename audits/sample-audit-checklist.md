# Sample Internal Audit Checklist — Access Management

**Organization:** Acme Corp (fictitious, for portfolio purposes)
**Audit Scope:** Access management controls
**Reference Frameworks:** ISO/IEC 27001 Annex A (A.5, A.8), NIST SP 800-53 (AC family)

| Control Area | Test Procedure | Evidence Requested | Result | Notes |
|---|---|---|---|---|
| MFA Enforcement | Confirm MFA is enforced for all privileged and remote access accounts | MFA policy configuration export from IdP | Pass | Verified via Azure AD conditional access policy |
| Quarterly Access Reviews | Confirm access reviews were performed and documented for the current quarter | Signed access review report | Pass | Reviewed and signed by 3 of 3 system owners |
| Timely Deprovisioning | Sample 10 terminated employees; confirm access was revoked within 24 hours | HR termination log + IAM deprovisioning timestamps | Fail | 2 of 10 sampled accounts revoked after SLA (avg. delay: 3 days) |
| Least Privilege (Admin Roles) | Confirm administrative access is limited to personnel with a documented business need | Privileged access list + role justifications | Pass | All 8 privileged accounts had documented justification on file |
| Password Policy | Confirm password policy meets minimum complexity and rotation requirements | Password policy configuration export | Pass | Meets NIST 800-63B guidance (length-based, no forced rotation, breach-checked) |

## Summary
4 of 5 controls tested operated effectively. One finding was identified related to deprovisioning timeliness; see remediation action below.

## Finding & Remediation
**Finding:** Deprovisioning SLA (24 hours) was not consistently met for terminated employees.
**Root Cause:** Manual, email-based handoff between HR and IT/IAM.
**Recommendation:** Automate deprovisioning via HRIS-to-IAM integration (see risk R-003 in [Sample Risk Register](../risk-assessments/sample-risk-register.md)).
**Owner:** IT/IAM
**Target Remediation Date:** [Date]
