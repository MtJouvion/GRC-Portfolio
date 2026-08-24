# NIST CSF 2.0 Control Mapping (Sample)

**Organization:** Acme Corp (fictitious, for portfolio purposes)
**Framework:** NIST Cybersecurity Framework (CSF) 2.0

| CSF Function | CSF Category | Example Control | Description | Implementation Status | Related Artifact |
|---|---|---|---|---|---|
| Govern (GV) | Roles, Responsibilities, and Authorities | GV.RR-02 | Security roles and responsibilities are defined and communicated across the organization | Implemented | [Access Control Policy](../policies/access-control-policy.md) |
| Identify (ID) | Risk Assessment | ID.RA-01 | Vulnerabilities in assets are identified and documented | Partially Implemented | [Sample Risk Register](../risk-assessments/sample-risk-register.md) |
| Identify (ID) | Asset Management | ID.AM-02 | Software platforms and applications are inventoried | Implemented | Asset inventory (not included in this sample) |
| Protect (PR) | Identity Management, Authentication, and Access Control | PR.AA-05 | Access permissions are managed, incorporating least privilege and separation of duties | Implemented | [Access Control Policy](../policies/access-control-policy.md) |
| Protect (PR) | Awareness and Training | PR.AT-01 | Personnel are provided security awareness training | Implemented | Security awareness training program (not included in this sample) |
| Detect (DE) | Continuous Monitoring | DE.CM-01 | Networks and network services are monitored to find potentially adverse events | Partially Implemented | SIEM/log monitoring program (not included in this sample) |
| Respond (RS) | Incident Management | RS.MA-01 | The incident response plan is executed once an incident is declared | Not Implemented | Incident response plan (planned) |
| Recover (RC) | Incident Recovery Plan Execution | RC.RP-01 | The recovery portion of the incident response plan is executed once initiated | Not Implemented | Business continuity / disaster recovery plan (planned) |

## Notes
This mapping is a sample excerpt, not a complete CSF 2.0 crosswalk. A full implementation would map every applicable subcategory to specific controls, owners, evidence, and maturity ratings, typically tracked in a GRC tool (e.g., ServiceNow GRC, Vanta, Drata) rather than a static document.
