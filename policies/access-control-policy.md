# Access Control Policy (Sample)

**Organization:** Acme Corp (fictitious, for portfolio purposes)
**Policy Owner:** GRC / Information Security
**Effective Date:** [Date]
**Review Cycle:** Annual

## 1. Purpose
This policy establishes requirements for granting, reviewing, modifying, and revoking access to Acme Corp information systems, applications, and data, in order to protect the confidentiality, integrity, and availability of company assets.

## 2. Scope
This policy applies to all employees, contractors, and third parties who access Acme Corp systems, networks, or data, regardless of location or device.

## 3. Policy Statements

### 3.1 Least Privilege
Access is granted based on job function and limited to the minimum level required to perform assigned duties.

### 3.2 Role-Based Access Control (RBAC)
Access rights are assigned through defined roles rather than granted individually, to ensure consistency and simplify review.

### 3.3 Access Provisioning
- Access requests require manager approval and, for sensitive systems, data/system owner approval.
- Provisioning is completed and logged by the IT/IAM team.

### 3.4 Access De-provisioning
- Access is revoked immediately upon termination and within 24 hours of a role change that no longer requires it.
- HR notifies IT/IAM of all terminations and transfers as part of the offboarding process.

### 3.5 Periodic Access Reviews
System and data owners review user access rights on a quarterly basis; discrepancies are remediated within 5 business days.

### 3.6 Privileged Access Management
Privileged (administrative) accounts are separate from standard user accounts, individually attributable, and subject to additional monitoring.

### 3.7 Multi-Factor Authentication (MFA)
MFA is required for all remote access and for all privileged/administrative access.

## 4. Roles and Responsibilities
- **System/Data Owners** — approve access requests and perform periodic reviews.
- **IT/IAM Team** — provision, modify, and revoke access; maintain access logs.
- **HR** — notify IT/IAM of terminations, transfers, and role changes.
- **Employees/Contractors** — use access only for authorized business purposes.

## 5. Related Controls (NIST SP 800-53 Rev. 5)
AC-2 (Account Management), AC-3 (Access Enforcement), AC-5 (Separation of Duties), AC-6 (Least Privilege), IA-2 (Identification and Authentication)

## 6. Enforcement
Violations of this policy may result in revocation of access and disciplinary action up to and including termination, consistent with company HR policy.

## 7. Review History
| Version | Date | Author | Summary |
|---|---|---|---|
| 1.0 | [Date] | D. McFadden | Initial version |
