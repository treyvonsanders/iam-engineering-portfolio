# IAM LAB 07 – Conditional Access and Zero Trust Security

## Lab Overview

This lab demonstrates an identity security assessment and the design of a proposed Conditional Access framework aligned with Zero Trust security principles within Microsoft Entra ID.

The assessment focused on authentication controls, privileged access, device compliance readiness, emergency access planning, and identity security gaps.

**Lab Status:** Assessment and Policy Design Completed  
**Implementation Status:** Pending Licensing and Device Prerequisites  
**Completion Date:** December 2026

---

## Objective

- Evaluate existing identity security controls.
- Review Conditional Access capabilities and licensing requirements.
- Assess baseline authentication protections.
- Identify privileged access risks.
- Evaluate device compliance readiness.
- Develop an emergency access strategy.
- Design Conditional Access policies aligned with Zero Trust.
- Document security findings and remediation recommendations.

---

## Business Scenario

ABC Corporation is evaluating its identity security infrastructure to improve protection against unauthorized access, compromised credentials, and administrative access risks.

As an IAM analyst, I am responsible for assessing the existing Microsoft Entra ID environment, identifying security gaps, and developing a proposed Conditional Access framework that supports Zero Trust security principles.

This assessment was conducted in a simulated enterprise environment.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Identity Provider | Microsoft Entra ID |
| License | Microsoft Entra ID Free |
| Management Portal | Microsoft Azure Portal |
| Test User 1 | Alex Morgan |
| Test User 2 | Sarah Johnson |
| Organization | ABC Corporation (Simulated) |
| Environment | Personal Cloud Lab |
| Security Framework | Zero Trust |
| Conditional Access Deployment | Not Performed |

---

## Zero Trust Security Principles

The proposed security framework incorporates three core Zero Trust principles:

### Verify Explicitly

Evaluate identity, authentication, device compliance, and available risk signals before granting access.

### Use Least Privilege Access

Limit access to the permissions necessary for authorized business activities.

### Assume Breach

Design security controls to reduce exposure, identify suspicious activity, and limit the potential impact of compromised identities.

---

## Assessment and Policy Design

### 4.1–4.2 – Review Conditional Access and Licensing

Navigated to the Microsoft Entra ID Conditional Access policy blade to evaluate available policy management capabilities.

The portal reported insufficient licensing, preventing custom Conditional Access policy creation.

| Capability | Licensing Requirement |
|---|---|
| Standard Conditional Access | Microsoft Entra ID P1 |
| Risk-Based Conditional Access | Microsoft Entra ID P2 |

Custom Conditional Access policies were not deployed.

### 4.3 – Review License Inventory

Reviewed the available license inventory within Microsoft Entra ID.

No account SKUs were listed.

The Microsoft 365 administration portal also restricted access using the consumer account associated with the lab environment.

These findings documented the licensing and administrative limitations affecting implementation.

### 4.4–4.6 – Assess Baseline Authentication Controls

Reviewed authentication evidence collected during previous IAM labs.

| Security Control | Observed Result |
|---|---|
| Security Defaults | Enabled |
| MFA Satisfaction | Observed |
| Interactive Legacy Client Sign-Ins | No Matching Events |
| Non-Interactive Legacy Client Sign-Ins | No Matching Events |
| Sign-In Review Period | Seven Days |

The absence of matching legacy authentication events does not independently establish that legacy authentication was actively tested or blocked.

Security defaults should remain enabled until an appropriately licensed replacement security framework is planned and validated.

### 4.7 – Review Privileged Role Assignments

Reviewed Global Administrator role assignments within Microsoft Entra ID.

One directory-scoped Global Administrator user assignment was visible.

This finding identified a potential administrative dependency and highlighted the importance of administrative redundancy and emergency access planning.

### 4.8 – Evaluate Device Compliance Readiness

Reviewed the Microsoft Entra ID device inventory.

| Assessment Area | Result |
|---|---|
| Device Inventory | Zero Devices |
| Device Compliance Validation | Not Performed |
| Device-Based Access Enforcement | Not Tested |

Device enrollment and a supported device compliance solution are required before device-based access controls can be implemented and validated.

### 4.9 – Develop Emergency Access Strategy

Reviewed the existing user inventory to assess emergency access readiness.

Three member accounts were visible. No dedicated emergency access accounts were identified during the review.

The user inventory alone could not establish the intended purpose of every account.

The proposed emergency access strategy includes:

- Establish two dedicated cloud-only emergency access accounts.
- Assign permanently active Global Administrator roles.
- Configure phishing-resistant authentication.
- Monitor emergency account sign-in activity.
- Establish sign-in alerts.
- Securely maintain emergency authentication credentials.
- Test emergency access procedures every 90 days.

No emergency access accounts were created during this assessment.

---

## Proposed Conditional Access Policy Framework

### 4.10 – Conditional Access Policy Matrix

| Policy ID | Target | Proposed Security Control |
|---|---|---|
| CA-01 | All Users | Require MFA |
| CA-02 | All Users | Block Legacy Authentication |
| CA-03 | Administrative Roles | Require Phishing-Resistant MFA |
| CA-04 | Sensitive Applications | Require Compliant Devices |
| CA-05 | High-Risk Sign-Ins | Block Access |
| CA-06 | High-Risk Users | Require Secure Password Change |

All six policies represent proposed security controls. None were deployed or tested in the lab environment.

---

## Proposed Deployment Strategy

Following acquisition of the required licensing and supporting infrastructure:

1. Establish and validate emergency access accounts.
2. Define appropriate emergency access policy exclusions.
3. Obtain the required Microsoft Entra ID licenses.
4. Establish device enrollment and compliance capabilities.
5. Configure proposed policies in report-only mode.
6. Pilot policies using designated test users.
7. Review sign-in logs and policy evaluation results.
8. Address identified access issues.
9. Gradually enforce validated security controls.
10. Monitor authentication activity and policy effectiveness.

---

## Security Findings and Recommendations

### 4.11 – Identity Security Assessment Findings

| Finding | Proposed Priority | Recommendation |
|---|---|---|
| Single Global Administrator and Emergency Access Gap | High | Establish Administrative Redundancy |
| Conditional Access Unavailable | High | Evaluate Entra ID P1 Licensing |
| Empty Device Inventory | Medium | Plan Device Enrollment and Compliance |
| Risk-Based Controls Unavailable | Medium | Evaluate Entra ID P2 Licensing |
| Sign-In Logs Available | Ongoing | Monitor Authentication Activity |

The priorities represent proposed remediation priorities within the simulated enterprise environment.

---

## Validation Results

| Assessment Activity | Result |
|---|---|
| Conditional Access Capabilities Reviewed | Completed |
| Licensing Restrictions Identified | Completed |
| Security Defaults Reviewed | Completed |
| Previous MFA Evidence Reviewed | Completed |
| Legacy Client Sign-In Evidence Reviewed | Completed |
| Privileged Role Assignments Reviewed | Completed |
| Device Inventory Reviewed | Completed |
| Emergency Access Strategy Designed | Completed |
| Six Conditional Access Policies Designed | Completed |
| Live Conditional Access Deployment | Not Performed |
| Conditional Access Enforcement Testing | Not Performed |
| Device Compliance Testing | Not Performed |
| Emergency Access Account Creation | Not Performed |

**Overall Result: Security Assessment and Proposed Policy Design Completed**

---

## IAM Concepts Demonstrated

- Identity and Access Management (IAM)
- Zero Trust Security
- Conditional Access
- Multi-Factor Authentication (MFA)
- Phishing-Resistant Authentication
- Least Privilege Access
- Privileged Access Management
- Emergency Access Planning
- Device Compliance
- Risk-Based Authentication
- Legacy Authentication
- Identity Security Assessment
- Security Policy Design
- Administrative Redundancy

---

## Scope and Limitations

- The assessment was conducted using Microsoft Entra ID Free.
- Custom Conditional Access deployment was restricted by licensing.
- All six Conditional Access policies were conceptual designs.
- Risk-based Conditional Access controls require Microsoft Entra ID P2.
- Device compliance enforcement requires supporting infrastructure.
- No devices were enrolled or evaluated for compliance.
- No emergency access accounts were created.
- Earlier authentication evidence was used to assess baseline security controls.
- Legacy authentication blocking was not independently tested.
- No proposed Conditional Access policies were deployed or validated through live enforcement.
- This assessment was performed in a simulated environment rather than a production enterprise tenant.

---

## Skills Demonstrated

- Microsoft Entra ID Administration
- Identity Security Assessment
- Conditional Access Policy Design
- Zero Trust Security Planning
- MFA Evidence Review
- Privileged Access Assessment
- Emergency Access Strategy Development
- Security Gap Identification
- Licensing Requirements Analysis
- Risk Prioritization
- Security Remediation Planning
- Technical Documentation

---

## Key Takeaways

- Zero Trust requires identity security decisions based on explicit verification rather than implicit trust.
- Conditional Access supports granular identity-based access controls.
- Licensing requirements must be evaluated before planning security implementations.
- Emergency access planning reduces administrative dependency and tenant lockout risks.
- Device-based access controls require appropriate enrollment and compliance infrastructure.
- Report-only evaluation and pilot testing help reduce deployment risks.
- Security assessments must distinguish observed findings from proposed controls.
- Policy design does not independently establish successful implementation or enforcement.

---

## Conclusion

This lab successfully demonstrated an identity security assessment and proposed Conditional Access framework within Microsoft Entra ID.

The assessment identified privileged access dependencies, licensing restrictions, emergency access gaps, and device compliance limitations.

Six Conditional Access policies were designed to support Zero Trust principles and strengthen the proposed identity security posture of ABC Corporation.

Although licensing and device prerequisites prevented live implementation, the exercise strengthened my understanding of enterprise identity security assessment, Conditional Access design, privileged access planning, and security remediation strategies.

## Technical Documentation

[View Full Lab 07 Technical Documentation and Screenshot Evidence (PDF)](./IAM-Lab-07-Conditional-Access-and-Zero-Trust-Security.pdf)
---

**Author:** Treyvon Sanders  
**Project:** Enterprise IAM Portfolio  
**Platform:** Microsoft Entra ID  
**Environment:** ABC Corporation – Simulated Enterprise Lab
