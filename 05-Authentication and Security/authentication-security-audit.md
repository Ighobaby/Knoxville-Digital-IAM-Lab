# Authentication and Identity Security Audit

## Project

Knoxville Digital Ltd – Microsoft Entra ID & Identity Access Management Lab

## Audit Reference

AUTH-AUDIT-001

## Assessment Date

14 December 2026

## 1. Purpose

The purpose of this assessment is to inspect the authentication security configuration of Knoxville Digital Ltd's Microsoft Entra ID tenant.

The assessment focuses on:

- Tenant Security Defaults.
- Authentication methods available to users.
- Passkey (FIDO2) configuration.
- Administrative permissions.
- Authentication monitoring and licensing limitations.
- Security observations and recommendations.

This is a configuration review and practical administration exercise. It is not a full penetration test or independent security certification.

## 2. Tenant Environment

| Item                        | Observed configuration  |
| --------------------------- | ----------------------- |
| Organisation                | Knoxville Digital Ltd   |
| Identity platform           | Microsoft Entra ID      |
| Licence                     | Microsoft Entra ID Free |
| Identity environment        | Cloud-only              |
| On-premises synchronisation | Disabled                |
| Security Defaults           | Enabled                 |

## 3. Security Defaults Assessment

### Finding

Security Defaults was inspected under the Microsoft Entra admin centre.

**Observed result: Enabled.**

Security Defaults provides Microsoft's baseline identity security configuration without requiring the organisation to create individual Conditional Access policies.

### Security significance

Security Defaults helps protect the tenant through baseline security requirements, including MFA-related protections and restrictions on legacy authentication.

It is important to distinguish Security Defaults from Conditional Access. Security Defaults does not provide the same granular policy customisation.

### Assessment

The tenant has Security Defaults enabled, which is a positive baseline security configuration.

## 4. Authentication Methods Policy Audit

The Authentication Methods Policies page was successfully accessed using the Global Administrator account.

The following configuration was observed:

| Authentication method            | Configuration       |
| -------------------------------- | ------------------- |
| Passkey (FIDO2)                  | All users – Enabled |
| Microsoft Authenticator          | All users – Enabled |
| SMS                              | Disabled            |
| Temporary Access Pass            | All users – Enabled |
| Hardware OATH tokens (Preview)   | Disabled            |
| Software OATH tokens             | All users – Enabled |
| Voice call                       | Disabled            |
| Password                         | All users – Enabled |
| Email OTP                        | All users – Enabled |
| Certificate-based authentication | Disabled            |
| Verified ID                      | Disabled            |
| QR code                          | Disabled            |

### Assessment observations

1. Microsoft Authenticator is enabled for all users.
2. Passkey (FIDO2) is enabled for all users.
3. SMS and voice call authentication are disabled.
4. Temporary Access Pass is enabled.
5. Software OATH tokens are enabled.

An enabled policy means a method is available to users within its configured scope. It does not prove that every user has registered or is actively using that method.

The Password entry represents the availability of password authentication; it should not be interpreted as a second authentication factor.

## 5. Passkey (FIDO2) Configuration Review

The Default passkey profile was inspected.

### Observed configuration

| Setting                  | Observed value          |
| ------------------------ | ----------------------- |
| Profile name             | Default passkey profile |
| Enable and target        | All users               |
| Allow self-service setup | Enabled                 |
| Enforce attestation      | Disabled                |
| Passkey types            | Device-bound, Synced    |
| Target specific AAGUIDs  | Disabled                |
| Key restrictions         | No                      |

### Technical interpretation

**Self-service setup**

Users can register their own passkeys without requiring an administrator to perform every registration manually.

**Attestation**

Attestation is not enforced in this profile. Attestation can provide information about an authenticator and help an organisation apply authenticator trust requirements.

**Passkey types**

Both device-bound and synced passkeys are permitted.

Device-bound passkeys are associated with a particular device or security key. Synced passkeys can be synchronised through supported passkey providers.

**AAGUID restrictions**

No specific authenticator AAGUID restrictions were configured.

AAGUIDs help identify authenticator models or types.

### Assessment

The organisation allows broad passkey registration flexibility.

For a business with stricter authenticator requirements, management could consider whether attestation enforcement or specific authenticator restrictions are appropriate.

These settings should be selected according to the organisation's security requirements and compatibility needs, rather than changed without a clear justification.

## 6. Administrative Access and Permission Testing

Two administrative accounts were used during the practical assessment.

### Dedicated Lab Administrator

The dedicated Knoxville Lab Administrator account was used to access Authentication Methods Policies.

**Observed result:** Access denied.

Error code: 403.

Portal message: Insufficient privileges to complete the operation.

The account previously had User Administrator and Dynamics 365 Administrator role assignments.

These assignments did not provide the required access to the Authentication Methods Policies area.

### Global Administrator

The everyday Global Administrator account was subsequently used.

**Observed result:** Authentication Methods Policies loaded successfully.

The authentication methods and default passkey profile could be inspected.

### Assessment

This exercise demonstrated that directory permissions must be considered when administering authentication policies.

The Authentication Policy Administrator role is relevant to managing authentication method policies.

The Privileged Authentication Administrator role has broader authority over authentication methods, including those of privileged users, and should be assigned cautiously.

The lab retained its existing role assignments during this assessment.

## 7. Authentication Registration Monitoring – Licensing Limitation

An attempt was made to access:

Authentication Methods → Monitoring → User registration details.

**Observed result:** Access denied.

Error code: 401.

Microsoft displayed the following message:

"A Microsoft Entra ID Premium license is required to use this feature."

### Impact

The tenant uses Microsoft Entra ID Free.

The central User Registration Details monitoring page was therefore unavailable during this assessment.

This means the lab could not use that page to produce a central report of users' registered authentication methods.

### Assessment

This is a licensing limitation, not evidence that authentication policies are incorrectly configured.

The dedicated administrator had previously completed Microsoft Authenticator registration during the lab setup. However, the central registration report could not be used to independently verify registrations across the tenant.

### Recommendation

For a production environment requiring central authentication registration reporting, assess the appropriate Microsoft Entra licensing requirements.

For this lab, record the limitation and use available account-level security information where possible.

## 8. Key Security Observations

| Reference | Observation                                                     | Assessment                                |
| --------- | --------------------------------------------------------------- | ----------------------------------------- |
| AUTH-001  | Security Defaults enabled                                       | Positive baseline                         |
| AUTH-002  | Microsoft Authenticator enabled for all users                   | Positive configuration                    |
| AUTH-003  | FIDO2 passkeys enabled for all users                            | Positive modern authentication capability |
| AUTH-004  | SMS and voice call disabled                                     | Reduces reliance on these methods         |
| AUTH-005  | Attestation not enforced                                        | Review against business requirements      |
| AUTH-006  | No specific AAGUID restrictions                                 | Review against business requirements      |
| AUTH-007  | Dedicated administrator lacks authentication policy permissions | Administrative access boundary            |
| AUTH-008  | Registration monitoring unavailable under Free licence          | Licensing limitation                      |

These observations are not all security vulnerabilities. Some are configuration choices, while others are operational or licensing limitations.

## 9. Recommendations

1. Retain Security Defaults unless a properly designed replacement security policy is introduced.
2. Encourage appropriate use of Microsoft Authenticator and phishing-resistant passkeys.
3. Assess whether passkey attestation and authenticator restrictions are required by business policy.
4. Maintain separation between everyday accounts and privileged administrative accounts.
5. Assign authentication policy management permissions only to administrators who require them.
6. Review authentication registration reporting requirements when considering future licensing.
7. Periodically review authentication methods and their permitted user scopes.

## 10. Evidence Collected

Screenshots:

1. Security Defaults showing Enabled.
2. Authentication Methods Policies showing the configured methods.
3. Default passkey profile configuration.
4. Authentication policy access using the Global Administrator account.
5. Registration monitoring page showing the Premium licensing restriction.
6. Dedicated administrator access-denied message, with diagnostic identifiers redacted.

## 11. Lab Limitations

The assessment was performed using Microsoft Entra ID Free.

The following limitations were encountered:

- Central User Registration Details monitoring required a Premium licence.
- The dedicated administrator did not have sufficient privileges to access Authentication Methods Policies.
- No Conditional Access policy was implemented as part of this exercise.
- The configuration review does not establish that every user has registered or uses every enabled authentication method.

These limitations have been recorded rather than represented as completed enterprise controls.

## 12. Skills Demonstrated

- Microsoft Entra ID authentication administration
- Security Defaults assessment
- Authentication methods policy inspection
- FIDO2 and passkey configuration
- Authentication attestation concepts
- AAGUID and authenticator restrictions
- Administrative role and permission assessment
- Microsoft Entra licensing awareness
- Security audit documentation
- Security recommendations and risk assessment
