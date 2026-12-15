# IAM LAB 02

## GROUPS AND ROLE-BASED ACCESS CONTROL (RBAC)

### Full Technical Documentation

[View Full Lab Report and Screenshot Evidence (PDF)](./IAM-Lab-02-Groups-and-RBAC.pdf)

---

## 1. Lab Overview

| Component | Details |
|---|---|
| Author | Treyv​on Sanders |
| Platform | Microsoft Entra ID |
| License | Microsoft Entra ID Free |
| Organization | ABC Corporation (Fictional) |
| Difficulty | Beginner |
| Lab Type | Hands-on IAM Implementation |
| Status | Completed — Group Membership Management |

## 2. Objective

Demonstrate centralized identity and access management through security groups and role-based access control concepts within Microsoft Entra ID.

The lab focuses on security group creation, membership assignment, membership removal, least privilege, and administrative audit verification.

## 3. Business Scenario

ABC Corporation requires a centralized approach to managing employee access across multiple departments.

As the IAM administrator, I am responsible for creating departmental security groups, assigning appropriate employee memberships, reviewing existing memberships, and removing memberships when business requirements change.

## 4. Lab Environment

- Microsoft Entra ID Free
- Microsoft Azure Portal
- Cloud-only test tenant
- Assigned security groups
- Microsoft Entra audit logs
- ABC Corporation simulated enterprise

## 5. Access Management Architecture

| Component | Configuration |
|---|---|
| Employee | Sarah Johnson |
| Department | Human Resources |
| Security Group | HR-Security-Group |
| Group Type | Security |
| Membership Type | Assigned |
| Identity Source | Cloud |

**Group Membership Flow:**

Identity Verification → Security Group Creation → Membership Assignment → Membership Review → Membership Removal → Audit Verification

## 6. Implementation

### Phase 1 — Existing User Verification

- Located Sarah Johnson in Microsoft Entra ID.
- Verified the existing employee identity.
- Confirmed the user type was Member.
- Confirmed the identity was cloud-based.

### Phase 2 — Security Group Creation

- Navigated to Groups > All groups.
- Created HR-Security-Group.
- Selected Security as the group type.
- Configured Assigned membership.
- Verified successful group creation.

### Phase 3 — Group Membership Assignment

- Opened HR-Security-Group.
- Selected Add members.
- Assigned Sarah Johnson to the security group.
- Verified direct group membership.

### Phase 4 — Membership Review and Removal

- Reviewed the employee's group membership.
- Removed Sarah Johnson from HR-Security-Group.
- Verified that the group membership was removed.
- Confirmed the employee's group list was empty.

### Phase 5 — Audit Log Verification

- Navigated to Sarah Johnson's audit logs.
- Reviewed GroupManagement activities.
- Verified successful membership assignment events.
- Verified successful membership removal events.
- Reviewed Activity, Target(s), and Modified Properties.

## 7. Security Principles Demonstrated

| Security Principle | Implementation |
|---|---|
| Least Privilege | Removing unnecessary group memberships |
| RBAC Concepts | Organizing identities by business responsibilities |
| Centralized Administration | Managing identities through security groups |
| Accountability | Reviewing administrative audit events |
| Access Governance | Reviewing and modifying group memberships |

## 8. Testing and Validation

| Test | Result |
|---|---|
| Existing user verification | Passed |
| Security group creation | Passed |
| Group membership assignment | Passed |
| Direct membership verification | Passed |
| Group membership removal | Passed |
| Audit log verification | Passed |
| Effective resource access | Not tested |

## 9. Troubleshooting

The initial group creation interface displayed a restricted Microsoft 365 group type.

Navigating directly to Groups > All groups > New group allowed the Security group type to be selected.

The underlying cause of the initial restriction was not independently established.

## 10. Technical Skills Demonstrated

- Microsoft Entra ID administration
- Security group management
- Assigned membership configuration
- Role-based access control concepts
- Group membership provisioning
- Group membership removal
- Least privilege principles
- Administrative audit log analysis
- Technical troubleshooting
- Security documentation

## 11. Lessons Learned

- Security groups simplify centralized identity administration.
- Group membership should reflect business requirements.
- Unnecessary memberships should be removed.
- Audit logs provide accountability for administrative changes.
- Security group membership alone does not grant resource permissions.
- Microsoft Entra directory roles and security groups serve different purposes.

## 12. Lab Conclusion

This lab successfully demonstrated security group creation, employee membership assignment, membership removal, and audit verification within Microsoft Entra ID.

The implementation supports foundational enterprise IAM practices, including centralized administration, least privilege, and access governance.

Effective application permissions and resource access were outside the scope of this lab.

---

**Author:** Treyvon Sanders

**Portfolio:** Enterprise Identity & Access Management

**Environment:** ABC Corporation — Simulated Enterprise
