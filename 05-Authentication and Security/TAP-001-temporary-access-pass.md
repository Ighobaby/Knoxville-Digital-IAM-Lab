# TAP-001 — Temporary Access Pass Administration and Redemption

**Project:** Knoxville Digital Ltd – Microsoft Entra ID & Identity Access Management Lab  
**Module:** Authentication and Security  
**Exercise reference:** TAP-001  
**Date:** 16 December 2026  
**Platform:** Microsoft Entra ID

## 1. Scenario

An employee, Daniel Okoro, requires a secure way to regain account access and register a replacement authentication method.

A Temporary Access Pass (TAP) provides time-limited access while the user establishes a strong authentication credential.

This exercise demonstrates the complete TAP lifecycle, from administrative creation through user redemption and replacement credential registration.

## 2. Objective

- Inspect a user's existing authentication methods.
- Create a time-limited, single-use TAP.
- Authenticate using the TAP.
- Register a replacement authentication method.
- Verify the TAP's redemption status.
- Document the security implications and limitations.

## 3. TAP creation and configuration

Navigated to:

**Microsoft Entra admin centre → Identity → Users → All users → Daniel Okoro → Authentication methods**

Inspected the available authentication method options and selected Temporary Access Pass.

Configured:

| Setting | Value |
|---|---|
| User | Daniel Okoro |
| Delayed start time | No delay |
| Activation duration | 1 hour |
| One-time use | Yes |

The TAP was successfully created.

### Initial verification

| Field | Result |
|---|---|
| Valid from | 16 December 2026, 11:15:59 AM |
| Valid until | 16 December 2026, 12:15:59 PM |
| Duration | 1 hour |
| One-time use | Yes |
| Is usable | Yes — Enabled by policy |

## 4. TAP redemption test

Opened a separate Microsoft Edge InPrivate browser session.

Navigated to:

https://aka.ms/mysecurityinfo

Used Daniel's lab account credentials and the newly issued TAP to authenticate.

**Observed result:**
- TAP authentication succeeded.
- Microsoft redirected the user to register an authentication method.
- The registration process completed successfully.

## 5. Replacement authentication registration

Registered Microsoft Authenticator for Daniel.

The administrator portal subsequently displayed:

| Field | Result |
|---|---|
| Authentication method | Microsoft Authenticator |
| Device | iPhone 11 |
| Registration date | 16 December 2026 |
| Default sign-in method | Microsoft Authenticator notification |
| System-preferred MFA | Enabled |

## 6. Post-redemption verification

Returned to Daniel's Authentication methods page.

The portal displayed the Temporary Access Pass under **Non-usable authentication methods**.

| Field | Result |
|---|---|
| Method | Temporary Access Pass |
| Detail | One time used |
| Registered | 16 December 2026 |
| Status | Non-usable |

This confirms that the single-use TAP was redeemed and is no longer usable.

The Microsoft Authenticator registration was also visible under usable authentication methods.

## 7. Security observations

1. A TAP should have a limited validity period appropriate to the recovery task.
2. Single-use configuration reduces the opportunity for repeated use.
3. TAP codes must be communicated securely and excluded from public documentation.
4. A successful TAP sign-in should be followed by registration of a suitable replacement authentication method.
5. Administrators should verify that the temporary credential has been consumed and that the replacement method is registered.
6. Where a device is genuinely lost, its authentication methods should be reviewed and removed where appropriate.
7. Sign-in activity should be reviewed if the circumstances suggest possible account compromise.

## 8. Findings and limitations

At the initial inspection, Daniel had no phone authentication method displayed.

Therefore, this exercise did not demonstrate removal of a previously registered lost-phone method.

The exercise successfully demonstrated TAP issuance, redemption and replacement authentication registration.

The administrator portal subsequently confirmed:
- Microsoft Authenticator registered on an iPhone 11.
- The TAP classified as one time used.
- The TAP listed under non-usable authentication methods.

The exercise did not independently test the removal of a lost device or investigate suspicious sign-in activity.

## 9. Evidence

- Screenshot of TAP configuration.
- Screenshot of TAP details before redemption.
- Screenshot of Daniel's Authentication methods after redemption.
- Screenshot showing Microsoft Authenticator registration.
- Screenshot showing TAP under non-usable methods with the detail One time used.

**Evidence handling:** Redact the TAP code, personal identifiers, device details where necessary, and other sensitive information before publishing screenshots.

## 10. Skills demonstrated

- Microsoft Entra ID authentication administration.
- Temporary Access Pass creation and configuration.
- Single-use credential management.
- Authentication recovery procedures.
- Microsoft Authenticator registration.
- Post-redemption verification.
- Authentication method status investigation.
- Security audit documentation.

## 11. Exercise outcome

**Status: COMPLETED — End-to-end TAP workflow successfully tested.**

The exercise demonstrates practical administration of a Temporary Access Pass, successful user authentication, replacement Microsoft Authenticator registration and verification that the single-use TAP was consumed.