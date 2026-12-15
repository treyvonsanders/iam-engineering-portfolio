# IAM LAB 05

## CONFIGURE SECURITY DEFAULTS

---

## 1. Lab Overview

| Component | Details |
|---|---|
| Author | Treyvon Sanders |
| Platform | Microsoft Entra ID |
| License | Microsoft Entra ID Free |
| Organization | ABC Corporation (Fictional) |
| Difficulty | Beginner |
| Lab Type | Hands-on IAM Security Validation |
| Test User | Alex Morgan |
| Completion Date | December 13, 2026 |
| Status | Completed — Security Configuration Review |

## 2. Objective

Demonstrate baseline identity security administration through security defaults verification, least privilege validation, authentication policy review, and legacy authentication monitoring within Microsoft Entra ID.

## 3. Business Scenario

ABC Corporation requires baseline identity security protections without premium identity licensing.

As the IAM administrator, I am responsible for reviewing existing security configurations, verifying administrative privileges, and investigating authentication activity for potential security risks.

## 4. Lab Environment

- Microsoft Entra ID Free
- Microsoft Azure Portal
- Cloud-only test tenant
- Alex Morgan — Standard Member Account
- Security Defaults
- Microsoft Authenticator
- Passkey (FIDO2)
- Microsoft Entra Sign-in Logs

## 5. Implementation Procedures

### 5.1 Verify Security Defaults

- Navigated to directory Properties.
- Opened Manage security defaults.
- Verified that security defaults were already enabled.
- Confirmed that no configuration changes were required.

**Result:** Security defaults enabled (recommended).

### 5.2 Verify Least Privilege

- Accessed the Alex Morgan user account.
- Reviewed assigned directory roles.
- Confirmed that no directory roles were assigned.

**Result:** Zero assigned directory roles.

### 5.3 Interactive Legacy Authentication Review

- Accessed interactive user sign-in logs.
- Applied 13 legacy authentication client filters.
- Reviewed authentication activity over a seven-day period.
- Investigated matching authentication events.

**Result:** No matching interactive legacy authentication activity was recorded.

### 5.4 Non-Interactive Legacy Authentication Review

- Accessed non-interactive user sign-in logs.
- Applied the same 13 legacy authentication client filters.
- Reviewed the previous seven days.
- Used 24-hour aggregation.

**Result:** No matching non-interactive legacy authentication activity was recorded.

### 5.5 Authentication Configuration Review

Reviewed previously verified authentication policy settings.

- Microsoft Authenticator — Enabled
- Passkey (FIDO2) — Enabled

### 5.6 Final User Account Validation

Verified the final configuration of the Alex Morgan test account.

| Account Component | Result |
|---|---|
| Account Status | Enabled |
| User Type | Member |
| Assigned Directory Roles | 0 |
| Group Memberships | 0 |
| Assigned Applications | 0 |
| Assigned Licenses | 0 |

## 6. Validation Results

| Validation Test | Result |
|---|---|
| Security Defaults | Enabled |
| Directory-Level Least Privilege | Verified |
| Interactive Legacy Authentication | No Matching Events |
| Non-Interactive Legacy Authentication | No Matching Events |
| Microsoft Authenticator Policy | Enabled |
| Passkey (FIDO2) Policy | Enabled |
| Final Account Configuration | Verified |
| Active Legacy Authentication Blocking Test | Not Independently Tested |

## 7. Security Concepts Demonstrated

- Baseline identity security
- Security defaults
- Multifactor authentication (MFA)
- Legacy authentication protection
- Principle of least privilege
- Directory role review
- Authentication monitoring
- Interactive and non-interactive sign-in analysis
- Security configuration validation

## 8. Security Considerations and Limitations

Security defaults provide baseline identity protection without requiring premium Microsoft Entra ID licensing.

Unlike Conditional Access, security defaults do not provide granular policy customization.

Security defaults were already enabled before this lab. No configuration changes were required.

The absence of matching legacy authentication events during the seven-day review does not independently prove that an attempted legacy authentication request would be blocked.

Active legacy authentication blocking was not independently tested.

## 9. Skills Demonstrated

- Microsoft Entra ID administration
- Identity security configuration review
- Authentication policy verification
- Least privilege validation
- Sign-in log filtering
- Legacy authentication investigation
- Security monitoring
- Evidence collection
- Technical documentation

## 10. Key Takeaways

- Configured security controls and observed authentication outcomes are distinct forms of evidence.
- Least privilege reduces unnecessary administrative access.
- Reviewing interactive and non-interactive sign-in logs improves authentication visibility.
- Security validation should distinguish configuration verification from active enforcement testing.
- Technical documentation supports repeatable security reviews and audit readiness.

## 11. Conclusion

Successfully completed the planned security defaults review within Microsoft Entra ID Free.

Verified that security defaults remained enabled, confirmed that the Alex Morgan test account had no assigned directory roles, and reviewed interactive and non-interactive sign-in logs for legacy authentication activity.

No matching legacy authentication events were identified during the seven-day review period.

This lab demonstrates practical experience in baseline identity security, authentication monitoring, least privilege validation, and enterprise IAM security documentation.

## Technical Documentation

[View Full Lab 05 Technical Documentation and Screenshot Evidence (PDF)](./IAM-Lab-05-Configure-Security-Defaults.pdf)
---

**Author:** Treyvon Sanders

**Project:** Enterprise Identity & Access Management Portfolio

**Environment:** Simulated Enterprise — ABC Corporation
