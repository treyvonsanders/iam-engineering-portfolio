
# IAM LAB 01
## USER CREATION AND IDENTITY LIFECYCLE MANAGEMENT
### Full Technical Documentation

[View Full Lab Report and Screenshot Evidence (PDF)](./IAM-Lab-01-User-Lifecycle-Management.pdf)

---
---

## 1. Lab Overview

| Component | Details |
|---|---|
| Author | Treyvon Sanders |
| Platform | Microsoft Entra ID |
| License | Microsoft Entra ID Free |
| Organization | ABC Corporation (Fictional) |
| Difficulty | Beginner |
| Lab Type | Hands-on IAM Implementation |
| Date | December 12, 2026 |
| Status | Core lifecycle demonstrated |

## 2. Objective

Demonstrate manual identity lifecycle management within Microsoft Entra ID by implementing the Joiner-Mover-Leaver (JML) lifecycle in a simulated enterprise environment.

The lab focuses on user provisioning, identity attribute management, authentication, least privilege, employee offboarding, and administrative audit verification.

## 3. Business Scenario

ABC Corporation is onboarding a new employee, Sarah Johnson, as an HR Manager.

As the IAM administrator, I am responsible for creating her digital identity, configuring organizational attributes, validating authentication, updating employee information following a promotion, and terminating access when she leaves the organization.

## 4. Lab Environment

- Microsoft Entra ID Free
- Microsoft Azure Portal
- Cloud-only test tenant
- Global Administrator account for lab administration
- Security defaults enabled
- Microsoft Authenticator
- Microsoft Entra audit logs
- Microsoft Entra sign-in logs

## 5. Identity Lifecycle Architecture


| Lifecycle Stage | Administrative Actions | Security Objective |
|---|---|---|
| Joiner (Onboarding) | Create user, configure attributes, register MFA | Establish a secure digital identity |
| Mover (Promotion) | Update employee job title | Maintain accurate identity information |
| Leaver (Offboarding) | Disable account and revoke sessions | Prevent unauthorized access |
| Audit and Validation | Review audit logs and sign-in logs | Ensure visibility and accountability |

**Identity Lifecycle Flow:**

Joiner → Mover → Leaver → Audit and Validation



## 6. Implementation

### Phase 1 — Joiner: Employee Onboarding

- Verified administrator privileges and tenant licensing.
- Verified that security defaults were enabled.
- Created a cloud-only member account for Sarah Johnson.
- Configured employee identity attributes.
- Assigned the HR Manager job title.
- Configured the HR department and company information.
- Verified successful account creation.
- Confirmed no unnecessary administrative roles or initial group assignments.
- Verified initial password change and successful sign-in.
- Registered Microsoft Authenticator.
- Reviewed user creation and authentication activity.

### Phase 2 — Mover: Employee Promotion

- Simulated an internal employee promotion.
- Updated Sarah Johnson's job title from HR Manager to HR Director.
- Verified the updated identity attributes.
- Reviewed administrative audit activity.

### Phase 3 — Leaver: Employee Offboarding

- Disabled the employee account.
- Revoked active sign-in sessions.
- Tested account access following disablement.
- Verified account access denial.
- Reviewed audit and sign-in logs.

## 7. Testing and Validation

| Validation Test | Result |
|---|---|
| Administrator privilege verification | Pass |
| Tenant licensing verification | Pass |
| Security defaults verification | Pass |
| User provisioning | Pass |
| Employee attribute configuration | Pass |
| Initial least-privilege configuration | Pass |
| Initial password change | Pass |
| Successful user sign-in | Pass |
| Microsoft Authenticator registration | Pass |
| Actual MFA authentication | Unverified |
| Employee job title modification | Pass |
| Mover entitlement review | Not documented |
| Account disablement | Pass |
| Session revocation confirmation | Pass |
| Account access denial | Pass |
| Audit and sign-in log review | Pass |

## 8. Security Controls Demonstrated

- Principle of least privilege
- Identity lifecycle management
- Account provisioning
- Identity attribute management
- Password management
- MFA registration
- Account disablement
- Session revocation
- Administrative accountability
- Identity monitoring

## 9. Troubleshooting and Findings

During implementation, authentication interruptions and sign-in failures were investigated using Microsoft Entra sign-in logs.

MFA registration was successful. However, the selected authentication event showed single-factor authentication. Actual MFA authentication therefore remains unverified.

Sign-in error 50089 was reviewed as an expired authentication flow token. Account properties and audit events independently confirmed account disablement.

## 10. Lessons Learned

- Identity lifecycle management requires accurate employee attributes.
- Business job titles do not automatically grant administrative privileges.
- Least privilege reduces unnecessary access.
- MFA registration and successful MFA authentication are different validation outcomes.
- Audit logs provide administrative accountability.
- Sign-in logs provide visibility into authentication activity.
- Account disablement and session revocation reduce unauthorized access risk.
- Technical documentation must distinguish verified results from unverified claims.

## 11. Technical Skills Demonstrated

- Microsoft Entra ID Administration
- Identity and Access Management (IAM)
- User Provisioning
- Identity Lifecycle Management
- Joiner-Mover-Leaver (JML)
- Identity Attribute Management
- Multifactor Authentication Registration
- Audit Log Analysis
- Sign-in Log Analysis
- User Offboarding
- Technical Documentation

## 12. Evidence and Documentation

The original lab documentation contains 27 evidence figures covering configuration, implementation, testing, and administrative validation.

Supporting technical documentation and screenshot evidence are available in the accompanying PDF, linked at the beginning of this README.

## 13. Scope and Limitations

The core manual Joiner-Mover-Leaver lifecycle was demonstrated.

The following remain unverified or outside the demonstrated scope:

- Actual MFA authentication
- Mover entitlement review
- Premium Conditional Access
- Automated Lifecycle Workflows
- Account deletion
- Application-specific access removal

## 14. Conclusion

This lab demonstrated the core manual identity lifecycle within Microsoft Entra ID Free.

Sarah Johnson was provisioned, authenticated, promoted, and offboarded within a simulated enterprise environment.

Administrative audit logs and sign-in logs were reviewed to support the observed implementation and validation results.

This exercise established a practical foundation for enterprise identity administration and subsequent IAM engineering labs.

---

**Lab Status:** Core lifecycle demonstrated; validation limitations documented.

**Environment:** Authorized, non-production educational lab.

**Organization:** ABC Corporation (Fictional).
