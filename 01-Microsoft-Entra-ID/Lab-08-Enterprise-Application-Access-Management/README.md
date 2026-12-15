# IAM LAB 08 – Enterprise Application Access Management

## Lab Overview

This lab demonstrates enterprise application access management within Microsoft Entra ID through the configuration of a non-gallery enterprise application, direct user assignment, application visibility validation, access revocation, and administrative audit log investigation.

The exercise demonstrates how IAM administrators manage application assignments throughout the access lifecycle while applying least privilege principles and maintaining administrative accountability.

**Lab Status:** Completed – Assignment and Visibility Objectives Passed  
**Completion Date:** December 14, 2026

---

## Objective

- Configure a non-gallery enterprise application.
- Verify application assignment requirements.
- Grant application access through direct user assignment.
- Validate assigned and unassigned user visibility.
- Remove application assignments.
- Verify post-revocation application visibility.
- Investigate administrative audit logs.
- Apply least privilege principles.
- Document configuration and validation evidence.

---

## Business Scenario

ABC Corporation requires controlled employee access to a simulated internal HR portal.

As an IAM analyst, I am responsible for configuring the enterprise application, managing approved user assignments, validating application visibility, and maintaining an administrative audit trail.

Alex Morgan receives an approved application assignment, while Sarah Johnson remains unassigned for comparison.

Alex Morgan's assignment is subsequently removed to simulate an application access revocation request.

This exercise was performed in a simulated enterprise environment.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Identity Provider | Microsoft Entra ID |
| License | Microsoft Entra ID Free |
| Management Portal | Microsoft Azure Portal |
| User Access Portal | Microsoft My Apps |
| Enterprise Application | ABC-HR-Portal |
| Application Type | Non-Gallery |
| Assigned Test User | Alex Morgan |
| Unassigned Test User | Sarah Johnson |
| Organization | ABC Corporation (Simulated) |
| Environment | Personal Cloud Lab |

---

## Implementation

### 5.1 – Review Enterprise Applications

Navigated to Enterprise applications and reviewed the All applications inventory.

The filtered application list displayed zero applications before the creation of ABC-HR-Portal.

### 5.2 – Configure a Non-Gallery Application

Selected New application and Create your own application.

Configured a new enterprise application named ABC-HR-Portal using the non-gallery integration option.

### 5.3 – Verify Application Creation

Reviewed the application overview and confirmed that ABC-HR-Portal was successfully created as an enterprise application within Microsoft Entra ID.

### 5.4 – Configure Assignment Requirements

Reviewed the enterprise application properties and verified the following settings:

| Application Property | Configuration |
|---|---|
| Enabled for Users to Sign In | Yes |
| Assignment Required | Yes |
| Visible to Users | Yes |

Requiring assignment establishes an Entra application access control that limits access through Entra to assigned identities.

### 5.5 – Review Initial Assignments

Navigated to the Users and groups section of ABC-HR-Portal.

Verified that no application assignments were present before granting access.

### 5.6 – Grant Alex Morgan Access

Added Alex Morgan directly to the enterprise application.

| Assignment Attribute | Result |
|---|---|
| User | Alex Morgan |
| Assignment Type | Direct User Assignment |
| Application | ABC-HR-Portal |
| Assigned Role | User |

The application assignment was successfully recorded.

### 5.7 – Validate Assigned-User Visibility

Signed in to Microsoft My Apps using Alex Morgan's test account.

Verified that ABC-HR-Portal appeared on the application dashboard.

This confirmed that the application was visible to the assigned user.

### 5.8 – Validate Unassigned-User Visibility

Signed in to Microsoft My Apps using Sarah Johnson's test account.

Verified that ABC-HR-Portal was not displayed on the application dashboard.

This confirmed the expected difference in application visibility between assigned and unassigned users.

### 5.9 – Revoke Application Assignment

Returned to the enterprise application's Users and groups section.

Removed Alex Morgan's application assignment.

Verified that no application assignments remained.

### 5.10 – Validate Post-Revocation Visibility

Returned to Alex Morgan's Microsoft My Apps dashboard.

Verified that ABC-HR-Portal was no longer visible following assignment removal.

This confirmed the expected application visibility change after revocation.

### 5.11 – Review Application Audit Logs

Reviewed the administrative audit logs associated with ABC-HR-Portal.

The audit logs recorded successful events associated with:

- Service principal creation.
- Service principal updates.
- Application role assignment.
- Application role assignment removal.

### 5.12 – Inspect Revocation Activity

Opened the audit event associated with Alex Morgan's assignment removal.

| Audit Attribute | Result |
|---|---|
| Activity | Remove app role assignment from user |
| Status | Success |
| Application | ABC-HR-Portal |
| Affected User | Alex Morgan |

The audit event confirmed that the administrative removal operation completed successfully.

### 5.13 – Verify Audit Targets

Reviewed the Targets section of the audit event.

Identified ABC-HR-Portal as the affected service principal and Alex Morgan as the affected user.

### 5.14 – Inspect Modified Properties

Reviewed the Modified Properties section of the removal event.

Examined previous assignment and user properties to obtain additional evidence of the administrative change.

---

## Application Access Lifecycle

| Stage | Alex Morgan | Sarah Johnson |
|---|---|---|
| Initial Assignment | Unassigned | Unassigned |
| Access Granted | Assigned | Unassigned |
| My Apps Validation | Application Visible | Application Not Visible |
| Assignment Revocation | Assignment Removed | Unassigned |
| Post-Revocation Validation | Application Not Visible | Remained Unassigned |

The exercise demonstrated the relationship between enterprise application assignments and user-facing application visibility.

---

## Administrative Audit Timeline

| Date and Time | Administrative Activity | Result |
|---|---|---|
| December 14, 2026 – 7:14:35 AM | Service Principal Creation | Success |
| December 14, 2026 – 7:25:58 AM | Application Role Assignment Grant | Success |
| December 14, 2026 – 7:41:55 AM | Application Role Assignment Removal | Success |

All timestamps reflect the local time displayed in the management portal.

---

## Testing and Validation

| Validation Test | Result | Evidence |
|---|---|---|
| Enterprise Application Creation | PASS | Figures 2–3 |
| Assignment Required Configuration | PASS | Figure 4 |
| Direct User Assignment | PASS | Figure 6 |
| Assigned-User Visibility | PASS | Figure 7 |
| Unassigned-User Visibility | PASS | Figure 8 |
| Assignment Removal | PASS | Figures 9–10 |
| Administrative Audit Trail | PASS | Figures 11–14 |
| Live SSO Authentication | Not Tested | No Live Application |
| Direct Application Access Denial | Not Tested | No Live Application |
| Existing Application Session Termination | Not Tested | Outside Validated Scope |

**Overall Result: Application Assignment, Visibility, Revocation, and Audit Verification Objectives Passed**

---

## IAM Concepts Demonstrated

- Identity and Access Management (IAM)
- Enterprise Application Administration
- Service Principal Management
- Application Access Lifecycle
- Direct User Assignment
- Application Role Assignment
- Least Privilege Access
- Access Revocation
- Application Visibility Validation
- Administrative Audit Logging
- Identity Security Monitoring
- Administrative Accountability

---

## Security Considerations

Enterprise application assignments should be granted according to approved business requirements and least privilege principles.

Application assignments should be removed when access is no longer required.

Administrative audit logs provide evidence of configuration changes, assignment grants, and assignment removals.

Application visibility in Microsoft My Apps provides useful assignment-related evidence but does not independently establish successful application authentication, backend authorization, or session termination.

---

## Recommended Troubleshooting Workflow

If an assigned enterprise application does not appear in Microsoft My Apps:

1. Verify that the user is signed in with the correct account.
2. Confirm that the correct Microsoft Entra ID tenant is selected.
3. Review the user's application assignment.
4. Verify that the application is visible to users.
5. Verify that the application is enabled for user sign-in.
6. Refresh the My Apps dashboard or initiate a new session.
7. Review administrative audit logs for assignment changes.
8. Review sign-in logs for authentication failures when applicable.

These steps represent recommended troubleshooting procedures rather than additional incidents encountered during this lab.

---

## Scope and Limitations

- The exercise was conducted in a Microsoft Entra ID Free personal cloud lab.
- ABC-HR-Portal was a simulated non-gallery enterprise application.
- Direct user assignments were used.
- No live HR application was integrated.
- End-to-end Single Sign-On (SSO) was not configured or tested.
- SAML and OpenID Connect authentication flows were not tested.
- Direct application sign-in denial was not independently validated.
- Backend application authorization was not tested.
- Existing application session termination was not validated.
- Application visibility was used as evidence of assignment-related changes.
- The exercise was conducted in a simulated enterprise environment rather than a production tenant.

---

## Skills Demonstrated

- Microsoft Entra ID Administration
- Enterprise Application Configuration
- Non-Gallery Application Creation
- Service Principal Management
- Direct User Assignment
- Application Access Management
- Access Revocation
- Microsoft My Apps Validation
- Administrative Audit Log Investigation
- Audit Target Analysis
- Modified Properties Analysis
- Least Privilege Access Management
- Evidence-Based Technical Documentation

---

## Key Takeaways

- Enterprise applications provide a mechanism for managing application assignments within Microsoft Entra ID.
- Application assignment requirements support controlled access through the identity provider.
- Least privilege principles help ensure that application assignments align with business requirements.
- Assigned and unassigned user testing provides comparative evidence of application visibility.
- Assignment removal should be followed by appropriate validation.
- Audit logs provide accountability for administrative access changes.
- Application visibility and successful application authentication are separate validation objectives.
- Technical conclusions should remain within the scope of the available evidence.

---

## Conclusion

This lab successfully demonstrated enterprise application assignment management within Microsoft Entra ID.

A non-gallery enterprise application was created, assignment requirements were verified, and Alex Morgan received an approved direct application assignment.

Assigned and unassigned user visibility was validated through Microsoft My Apps. Alex Morgan's assignment was subsequently removed, and the expected application visibility change was confirmed.

Administrative audit logs were investigated to verify service principal creation, application assignment, and assignment removal activities.

The exercise strengthened my practical understanding of enterprise application administration, least privilege access management, access revocation, administrative accountability, and evidence-based IAM validation.

## Technical Documentation

[View Full Lab 08 Technical Documentation and Screenshot Evidence (PDF)](./IAM-Lab-08-Enterprise-Application-Access-Management.pdf)
---

**Author:** Treyvon Sanders  
**Project:** Enterprise IAM Portfolio  
**Platform:** Microsoft Entra ID  
**Environment:** ABC Corporation – Simulated Enterprise Lab
