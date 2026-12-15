
# IAM LAB 04

## MULTIFACTOR AUTHENTICATION & PASSWORDLESS AUTHENTICATION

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
| Status | Completed — MFA Validation and Passwordless Method Verification |

## 2. Objective

Demonstrate identity security administration through multifactor authentication (MFA), passwordless authentication method verification, authentication troubleshooting, and sign-in log analysis within Microsoft Entra ID.

The lab focuses on verifying authentication policies, reviewing registered authentication methods, observing MFA challenges, and validating authentication requirements through administrative sign-in logs.

## 3. Business Scenario

ABC Corporation requires secure authentication mechanisms to protect employee identities and reduce the risk of unauthorized account access.

As the IAM administrator, I am responsible for reviewing authentication policies, verifying employee authentication methods, investigating authentication behavior, and validating that multifactor authentication requirements are satisfied.

## 4. Lab Environment

- Microsoft Entra ID Free
- Microsoft Azure Portal
- Default Directory
- Cloud-only test tenant
- Microsoft My Sign-ins
- Microsoft Authenticator
- FIDO2 passkey
- Safari on macOS

### Test Identity

| Component | Details |
|---|---|
| User | Alex Morgan |
| Account Type | Cloud-only test user |
| Authentication Method | Microsoft Authenticator |
| Passwordless Method | FIDO2 Passkey |

## 5. Technical Concepts

### Multifactor Authentication (MFA)

Multifactor authentication strengthens identity security by requiring multiple independent authentication factors.

### Passwordless Authentication

Passwordless authentication reduces reliance on traditional passwords by using alternative authentication methods such as FIDO2 passkeys.

### FIDO2 Passkeys

FIDO2 passkeys provide phishing-resistant authentication using public-key cryptography.

### Number Matching

Microsoft Authenticator number matching requires users to match a number displayed during the authentication process.

### Authentication Requirement Satisfaction

An MFA requirement may be satisfied through previous authentication without presenting a new challenge during every sign-in.

## 6. Implementation

### Phase 1 — Tenant Security Baseline Verification

- Reviewed Microsoft Entra ID tenant properties.
- Confirmed security defaults were enabled.
- Reviewed existing authentication method policies.
- Verified enabled and disabled authentication methods.

### Phase 2 — Authentication Method Policy Review

| Authentication Method | Observed Status |
|---|---|
| Passkey (FIDO2) | Enabled |
| Microsoft Authenticator | Enabled |
| Temporary Access Pass | Enabled |
| Software OATH Tokens | Enabled |
| Password | Enabled |
| Email OTP | Enabled |
| SMS | Disabled |
| Voice Call | Disabled |

Existing policy settings were reviewed rather than newly configured during this lab.

### Phase 3 — User Authentication Method Verification

- Located Alex Morgan within Microsoft Entra ID.
- Reviewed registered authentication methods.
- Verified Microsoft Authenticator registration.
- Verified FIDO2 passkey registration.
- Reviewed system-preferred MFA information.
- Cross-checked authentication methods through the user-side Security info page.

### Phase 4 — Authentication Testing and Troubleshooting

- Performed password-based sign-in testing.
- Investigated why a fresh MFA challenge was not initially presented.
- Reviewed interactive sign-in logs.
- Compared authentication requirements.
- Identified evidence of previously satisfied MFA requirements.

### Phase 5 — MFA Challenge Verification

- Reviewed available identity verification options.
- Selected Microsoft Authenticator.
- Observed a number-matching approval challenge.
- Reviewed subsequent successful user sign-in activity.

### Phase 6 — Sign-in Log Analysis

- Accessed Microsoft Entra ID sign-in logs.
- Reviewed interactive authentication events.
- Identified a successful My Sign-ins event.
- Verified sign-in error code 0.
- Confirmed the multifactor authentication requirement.
- Reviewed Conditional Access status.

### Phase 7 — Authentication Details Verification

- Opened the successful sign-in event.
- Reviewed the Authentication Details tab.
- Confirmed that MFA was required.
- Verified that the authentication requirement was previously satisfied.
- Confirmed the authentication success result.

## 7. Testing and Validation

| Validation Activity | Result |
|---|---|
| Security defaults verification | Passed |
| Authentication method policy review | Passed |
| Microsoft Authenticator registration | Verified |
| FIDO2 passkey registration | Verified |
| Number-matching challenge | Observed |
| User-side sign-in activity | Successful |
| Administrator-side sign-in logs | Verified |
| MFA requirement satisfaction | Verified |
| Sign-in error code | 0 |
| Conditional Access status | Not Applied |
| Original authentication method for final event | Not independently established |

## 8. Troubleshooting and Findings

### Issue

A password-based sign-in did not consistently generate a new MFA challenge.

### Investigation

Reviewed interactive sign-in logs, authentication requirements, registered authentication methods, and detailed authentication records.

### Findings

The final successful authentication event indicated that the MFA requirement had been previously satisfied.

A Microsoft Authenticator number-matching challenge was also observed during testing.

However, the final authentication record did not independently establish which original authentication method satisfied the MFA requirement.

### Outcome

Successfully validated MFA requirement satisfaction through administrative authentication records without assuming that every successful sign-in required a new MFA challenge.

## 9. Security Principles Demonstrated

- Defense in depth
- Identity protection
- Strong authentication
- Phishing-resistant authentication concepts
- Authentication policy verification
- Security monitoring
- Evidence-based security validation

## 10. Skills Demonstrated

- Microsoft Entra ID Administration
- Multifactor Authentication (MFA)
- Passwordless Authentication Concepts
- Microsoft Authenticator Verification
- FIDO2 Passkey Verification
- Authentication Method Policy Review
- Sign-in Log Analysis
- Authentication Troubleshooting
- Identity Security Monitoring
- Security Control Validation
- Technical Documentation

## 11. Lessons Learned

- Registered authentication methods and actual authentication method usage are separate concepts.
- MFA requirements may be satisfied through previous authentication.
- A successful sign-in does not independently identify the authentication method used.
- FIDO2 passkeys and Microsoft Authenticator provide different authentication experiences.
- Sign-in logs are essential for investigating authentication behavior.
- Security validation should be based on documented evidence rather than assumptions.

## 12. Scope and Limitations

This lab was conducted using Microsoft Entra ID Free within a simulated enterprise environment.

Existing authentication policies were reviewed. Custom Conditional Access policy implementation was not performed.

FIDO2 passkey registration was verified, but a separate successful passwordless sign-in was not independently established by the documented evidence.

The final successful authentication event confirmed MFA requirement satisfaction without independently identifying the original authentication method.

## 13. Conclusion

This lab demonstrated practical identity security administration within Microsoft Entra ID through authentication policy review, registered authentication method verification, MFA challenge observation, authentication troubleshooting, and sign-in log analysis.

The implementation strengthened my understanding of modern authentication mechanisms, identity protection, and evidence-based security control validation within an enterprise IAM environment.

---

## Technical Documentation

[View Full Lab 04 Technical Documentation and Screenshot Evidence (PDF)](./IAM-Lab-04-MFA-and-Passwordless-Authentication.pdf)
