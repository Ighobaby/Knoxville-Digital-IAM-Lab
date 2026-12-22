# AUD-001 — Microsoft Entra Sign-in Investigation

## 1. Investigation Overview

**Investigation ID:** AUD-001  
**Application:** Azure Portal  
**Resource:** Azure Resource Manager  
**Date:** 20 December 2026  
**Investigation Type:** Interactive user sign-in review  
**Environment:** Knoxville Digital Ltd — Microsoft Entra ID Free

## 2. Objective

To investigate a recorded Azure Portal sign-in, review its authentication and security evaluation, assess device posture and interpret the available evidence.

## 3. Sign-in Evidence

| Field | Recorded Value |
|---|---|
| Sign-in status | Success |
| Application | Azure Portal |
| Resource | Azure Resource Manager |
| Client application | Browser |
| User type | Member |
| Authentication requirement | Single-factor authentication |
| Continuous Access Evaluation | No |
| Conditional Access summary | Not applied |
| Additional details | MFA requirement satisfied by claim in the token |

## 4. Security Policy Assessment

The Conditional Access details showed:

| Field | Finding |
|---|---|
| Policy | Security Defaults |
| Policy state | Enabled |
| Result | Success |
| User assignment | Matched |
| Resource assignment | Matched |
| Resource | Azure Resource Manager |

Security Defaults was enabled and returned a successful result for this sign-in.

No custom Conditional Access policy was applied.

## 5. Authentication Assessment

The authentication details showed:

- First-factor requirement satisfied by a claim in the token.
- Previously satisfied: Yes.
- Authentication requirement: Single-factor authentication.

**Interpretation:**

The evidence indicates that the first-factor requirement was already satisfied through a token claim. The available information does not establish that a fresh MFA challenge occurred during this particular sign-in.

## 6. Device Assessment

| Field | Recorded Value |
|---|---|
| Operating system | Windows 10 |
| Browser | Firefox 162.0 |
| Device compliant | No |
| Device managed | No |
| Device platform condition | Not configured |
| Token protection | Unbound |

The device was recorded as unmanaged and non-compliant.

A successful sign-in does not automatically establish that a device meets an organisation's preferred security requirements.

## 7. Location Assessment

The portal recorded the sign-in location as London, Greater London, United Kingdom.

IP-based geolocation may not accurately represent a user's physical location. It should not be used alone to conclude that a user travelled or accessed an account from an unexpected location.

## 8. Investigation Findings

1. The Azure Portal sign-in was successful.
2. Security Defaults was enabled and returned a successful result.
3. No custom Conditional Access policy was applied.
4. The first-factor requirement was satisfied through a claim in the token.
5. The device was recorded as unmanaged and non-compliant.
6. The available evidence does not establish a security breach.

## 9. Recommended Administrative Actions

In a production environment, an IAM administrator should:

- Review whether unmanaged devices should access the relevant resources.
- Assess whether additional device-based access controls are appropriate.
- Review authentication requirements and existing security policies.
- Investigate unusual sign-in patterns using supporting evidence rather than relying on IP geolocation alone.

## 10. Investigation Conclusion

The sign-in was successful and Security Defaults returned a successful result. However, the device was not marked as managed or compliant.

The evidence does not establish a security breach or confirm that a fresh MFA challenge occurred during the event.

The investigation demonstrates how an IAM administrator can interpret sign-in logs, review security policy evaluation, assess device posture and make evidence-based recommendations.

## 11. Skills Demonstrated

- Microsoft Entra sign-in log investigation.
- Authentication requirement interpretation.
- Security Defaults assessment.
- Device posture assessment.
- Conditional Access evaluation awareness.
- Evidence-based security reporting.

## 12. Scope and Limitations

This investigation was conducted in a fictional learning tenant using Microsoft Entra ID Free.

No production systems or real employee records were involved.

The investigation reflects the information available in the recorded sign-in event and does not claim a full security incident response.

## 13. Screenshots

### Sign-in log overview
![Sign-in log overview](screenshots/Sign-in-overview.png)

### Sign-in security details
![Sign-in security details](screenshots/Sign-in-Security-details.png)