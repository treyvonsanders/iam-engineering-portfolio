# IAM LAB 06 – Authentication Failure Investigation

## Lab Overview

This lab demonstrates the investigation, diagnosis, and validation of an authentication failure within Microsoft Entra ID.

A controlled failed sign-in was generated using an intentionally incorrect password. Microsoft Entra ID sign-in logs and authentication details were analyzed to identify the root cause and verify subsequent successful account access.

**Lab Status:** Completed – Pass  
**Completion Date:** December 14, 2026

---

## Objective

- Establish baseline authentication activity.
- Simulate a controlled authentication failure.
- Investigate Microsoft Entra ID sign-in logs.
- Interpret authentication error codes.
- Identify the root cause of a failed sign-in.
- Differentiate primary authentication failures from MFA failures.
- Validate successful account access following the failure.

---

## Business Scenario

ABC Corporation's Identity and Access Management team receives a report that an employee is experiencing difficulty accessing corporate resources.

As an IAM analyst, I am responsible for investigating the authentication failure, identifying the underlying cause, and verifying that the employee can successfully access their account.

This simulated scenario demonstrates a common enterprise IAM troubleshooting workflow.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Identity Provider | Microsoft Entra ID |
| License | Microsoft Entra ID Free |
| Management Portal | Microsoft Azure Portal |
| Application | My Signins |
| Test Account | Alex Morgan |
| User Type | Member |
| Operating System | macOS |
| Browser | Safari |
| Environment | Personal Cloud Lab |
| Organization | ABC Corporation (Simulated) |

---

## Implementation

### 4.1 – Review Baseline Sign-In Activity

Reviewed interactive sign-in logs for the Alex Morgan test account to establish a baseline of authentication activity.

A successful sign-in was identified at 5:13:04 AM.

### 4.2 – Simulate a Failed Sign-In

Performed a single controlled authentication attempt using an intentionally incorrect password.

The Microsoft sign-in interface rejected the invalid credentials.

### 4.3 – Investigate the Failed Sign-In

Reviewed Microsoft Entra ID interactive sign-in logs and located the corresponding failed authentication event.

| Attribute | Result |
|---|---|
| Time | 5:13:45 AM |
| Application | My Signins |
| Sign-In Status | Failure |
| Error Code | 50126 |

### 4.4 – Investigate Detailed Failure Information

Opened the sign-in activity details and reviewed the Basic Info section.

The recorded failure reason indicated an invalid username or password.

Because the incorrect password was intentionally submitted during the controlled test, the root cause was confirmed as an invalid password.

### 4.5 – Analyze Authentication Details

Reviewed the Authentication Details section to identify the authentication method and failure stage.

| Attribute | Result |
|---|---|
| Authentication Method | Password |
| Method Detail | Password in the cloud |
| Succeeded | False |
| Failure Stage | Primary Authentication |
| Root Cause | Invalid Password |

The investigation confirmed that the failure occurred during primary password authentication rather than during an MFA challenge.

### 4.6 – Validate Successful Authentication Recovery

Reviewed subsequent sign-in activity to confirm that the test account remained accessible.

| Attribute | Result |
|---|---|
| Time | 5:31:52 AM |
| Application | My Signins |
| Sign-In Status | Success |
| Error Code | 0 |
| Account Access | Verified |

No account lockout or password reset was required.

---

## Root Cause Analysis

**Issue:** Failed authentication attempt.

**Evidence:** Microsoft Entra ID sign-in error code 50126 and unsuccessful cloud password validation.

**Root Cause:** An intentionally incorrect password was submitted during the controlled authentication test.

**Resolution Validation:** A subsequent successful sign-in confirmed that the account remained accessible.

---

## Authentication Investigation Timeline

| Time | Event | Result |
|---|---|---|
| 5:13:04 AM | Baseline sign-in | Success |
| 5:13:45 AM | Controlled invalid-password attempt | Failure – 50126 |
| 5:31:52 AM | Subsequent sign-in | Success – 0 |

---

## Validation Results

| Validation Test | Result |
|---|---|
| Baseline sign-in activity reviewed | PASS |
| Invalid credentials rejected | PASS |
| Failed sign-in recorded | PASS |
| Authentication error code identified | PASS |
| Root cause confirmed | PASS |
| Authentication method analyzed | PASS |
| Failure stage identified | PASS |
| Subsequent account access verified | PASS |
| Technical screenshot evidence captured | PASS |

**Overall Lab Result: PASS**

---

## IAM Concepts Demonstrated

- Identity and Access Management (IAM)
- Authentication Troubleshooting
- Sign-In Log Analysis
- Authentication Error Code Interpretation
- Primary Authentication
- Cloud Password Validation
- Authentication Event Correlation
- Root Cause Analysis
- Account Access Validation
- Security Monitoring
- Technical Documentation

---

## Security Considerations

Authentication failures should be investigated using available sign-in logs and authentication details before initiating corrective actions.

A failed sign-in does not automatically indicate account compromise.

In an enterprise environment, additional investigation may be necessary to distinguish incorrect credentials from suspicious authentication activity.

---

## Scope and Limitations

- The investigation involved a single controlled invalid-password attempt.
- The exercise was performed in a personal Microsoft Entra ID Free lab environment.
- Account lockout and password reset procedures were not required or tested.
- The exact authentication method used during the subsequent successful sign-in was not independently verified.
- A successful sign-in does not independently confirm that a fresh MFA challenge occurred.
- The exercise did not involve an actual compromised account or production security incident.

---

## Skills Demonstrated

- Microsoft Entra ID administration
- Authentication failure investigation
- Identity troubleshooting
- Security log analysis
- Error code interpretation
- Root cause identification
- Account access verification
- Evidence collection
- Technical reporting

---

## Key Takeaways

- Sign-in logs provide valuable evidence when investigating authentication failures.
- Error codes help narrow down potential authentication issues.
- Authentication details help identify the method and stage at which authentication failed.
- Primary authentication failures should be distinguished from MFA failures.
- Subsequent successful access should be validated before concluding an investigation.
- Technical conclusions should remain within the scope of the available evidence.

---

## Conclusion

This lab successfully demonstrated the investigation of a controlled authentication failure using Microsoft Entra ID.

By analyzing interactive sign-in logs, error codes, activity details, and authentication methods, I identified an invalid password as the root cause and verified subsequent successful account access.

The exercise strengthened my practical understanding of identity troubleshooting, authentication monitoring, root cause analysis, and evidence-based IAM investigations.

## Technical Documentation

[View Full Lab 06 Technical Documentation and Screenshot Evidence (PDF)](./IAM-Lab-06-Authentication-Failure-Investigation.pdf)
---

**Author:** Treyvon Sanders  
**Project:** Enterprise IAM Portfolio  
**Platform:** Microsoft Entra ID  
**Environment:** ABC Corporation – Simulated Enterprise Lab
