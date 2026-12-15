# IAM LAB 03

## DIRECTORY ROLES AND LEAST PRIVILEGE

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
| Status | Core Scenario Completed — Additional Permission Validation Pending |

## 2. Objective

Demonstrate directory role management, delegated administration, least privilege, password reset operations, privilege revocation, and administrative audit verification within Microsoft Entra ID.

## 3. Business Scenario

ABC Corporation requires an IT Support Specialist to perform limited administrative tasks without receiving unnecessary Global Administrator privileges.

As the IAM administrator, I am responsible for assigning appropriate directory roles, validating delegated administrative capabilities, troubleshooting permission issues, and removing elevated privileges when they are no longer required.

## 4. Lab Environment

- Microsoft Entra ID Free
- Cloud-only non-production tenant
- Existing Global Administrator account
- Alex Morgan — IT Support Specialist
- Sarah Johnson — Non-administrative test user
- Separate browser session for delegated administration testing

## 5. Security Concepts

- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Delegated Administration
- Directory Role Management
- Privilege Revocation
- Administrative Auditing
- Separation of Administrative Responsibilities

## 6. Implementation

### Phase 1 — Administrative Environment Verification

- Verified the existing Global Administrator role assignment.
- Confirmed administrative authority to manage directory roles.
- Preserved the existing administrator account configuration.

### Phase 2 — User Account Provisioning

- Created Alex Morgan as a standard Member account.
- Established a baseline without initial administrative role assignments.
- Verified successful account creation.

### Phase 3 — Directory Role Assignment

- Reviewed the built-in Helpdesk Administrator role.
- Assigned the role directly to Alex Morgan.
- Verified the directory role assignment.
- Avoided granting Global Administrator privileges to the test identity.

### Phase 4 — Delegated Administration Testing

- Authenticated as Alex Morgan using a separate browser session.
- Verified delegated directory access.
- Attempted to reset Sarah Johnson's password.
- Identified an account-state issue affecting the password reset.
- Successfully completed the delegated password reset after account enablement.

### Phase 5 — Privilege Revocation and Security Cleanup

- Removed the Helpdesk Administrator role from Alex Morgan.
- Verified that no directory roles remained assigned.
- Restored Sarah Johnson's disabled account status.

### Phase 6 — Audit Log Verification

Reviewed Microsoft Entra ID audit logs to verify:

- Successful administrative password reset.
- Account enablement.
- Account disablement.
- Directory role removal.
- Administrative activity outcomes and associated identities.

## 7. Troubleshooting and Resolution

| Component | Details |
|---|---|
| Issue | Delegated password reset was initially blocked |
| Investigation | Reviewed assigned permissions and target account status |
| Finding | Sarah Johnson's account was disabled |
| Resolution | An authorized administrator enabled the target account |
| Result | Alex Morgan successfully completed the password reset |
| Security Cleanup | Target account returned to its disabled state |

This scenario demonstrated the importance of reviewing both administrative permissions and account status when troubleshooting identity management operations.

## 8. Testing and Validation

| Validation Test | Result |
|---|---|
| Administrator authority verification | Passed |
| User account provisioning | Passed |
| Helpdesk Administrator assignment | Passed |
| Delegated sign-in | Passed |
| Delegated directory access | Passed |
| Password reset after account enablement | Passed |
| Directory role removal | Passed |
| Account-state cleanup | Passed |
| Password reset audit verification | Passed |
| Cleanup audit verification | Passed |
| Restricted role-assignment test | Not documented |
| Post-removal fresh-session permission retest | Not documented |
| Role-assignment audit event | Not captured |

## 9. Technical Skills Demonstrated

- Microsoft Entra ID administration
- Directory role assignment and removal
- Role-based access control
- Least privilege implementation
- Delegated password administration
- Identity provisioning
- Identity and permission troubleshooting
- Administrative audit log analysis
- Privilege revocation
- Technical documentation

## 10. Lessons Learned

- Administrative role assignment alone does not guarantee successful execution of an operation.
- Account status and effective permissions must be considered during troubleshooting.
- Delegated administration reduces the need for highly privileged accounts.
- Elevated permissions should be removed when no longer required.
- Audit logs provide evidence of administrative activity and security-related changes.
- A fresh-session permission retest is necessary to validate effective privilege revocation.

## 11. Conclusion

This lab demonstrated delegated administrative operations within Microsoft Entra ID using the Helpdesk Administrator role.

The core scenario was successfully implemented without granting Global Administrator privileges to the test identity. Password reset operations, role removal, account-state cleanup, and associated audit events were documented.

Additional negative permission testing and role-assignment audit evidence remain necessary for comprehensive permission validation.

## 12. Technical Documentation

The full technical documentation contains implementation procedures, configuration details, screenshot evidence, troubleshooting activities, and validation results.

[View Full Lab 03 Technical Documentation (PDF)](./IAM-Lab-03-Directory-Roles-and-Least-Privilege.pdf)

---

*Part of the Enterprise Identity & Access Management Portfolio by Treyvon Sanders.*
