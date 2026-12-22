# Microsoft Entra ID & Identity Access Management – Enterprise Administration Lab

## Project Overview

This portfolio demonstrates practical identity and access management (IAM) administration using Microsoft Entra ID.

The lab is based on a fictional organisation, **Knoxville Digital Ltd**. It uses sample employee identities and scenarios to demonstrate how an IAM administrator can manage user accounts, group access, identity lifecycles and authentication security.

The project combines hands-on configuration, verification, security assessment and documented policy design.

## Environment

- **Platform:** Microsoft Entra ID
- **Tenant:** Knoxville Digital Ltd (test environment)
- **Licence:** Microsoft Entra ID Free
- **Identity model:** Cloud-only users and groups
- **Evidence:** Portal screenshots, configuration checks and practical exercise records
- **Data:** Fictional identities and sample business scenarios

No real employee credentials or production company data are included.

## Practical Work

| Area | Work demonstrated | Status |
|---|---|---|
| Tenant baseline | Reviewed tenant configuration, users, groups and administrative roles | Completed |
| Administrative access | Tested a dedicated administrator's access to user information | Completed |
| Group administration | Added and removed a user from a department security group | Completed |
| Group ownership | Assigned and verified ownership of the Finance security group | Completed |
| Joiner process | Created a new employee account and assigned department access | Completed |
| Mover process | Changed an employee's department and transferred group membership | Completed |
| Leaver process | Disabled an account, removed group access and revoked sessions | Completed |
| Authentication security | Audited authentication methods, Security Defaults and passkey settings | Completed in tenant |
| Temporary Access Pass | Created and redeemed a one-time TAP, then registered Microsoft Authenticator | Completed end-to-end |
| Conditional Access | Designed example policies and assessed licensing requirements | Design only |
| Audit and investigation | Investigated Entra sign-in activity, Security Defaults, device posture and password-change audit events | Completed |

## Key Practical Scenarios

### 1. Identity lifecycle management

Demonstrated the Joiner, Mover and Leaver (JML) process:

- Creating a new employee identity.
- Assigning access through department security groups.
- Removing old access when an employee changes department.
- Disabling an account and revoking sessions when an employee leaves.

### 2. Authentication security

Audited the tenant's authentication method configuration and examined the difference between an authentication method being enabled by policy and a user actually registering that method.

Completed an end-to-end Temporary Access Pass exercise, including successful sign-in and registration of Microsoft Authenticator.

### 3. Conditional Access policy design

Designed example policies for:

- Requiring MFA for Finance employees outside trusted locations.
- Strengthening protection for privileged accounts.
- Blocking legacy authentication.

These policies were not deployed. Custom Conditional Access policy creation requires an appropriate premium licence, which was not available in this lab.

## Important Findings and Limitations

- Security Defaults were enabled in the tenant.
- Authentication method availability did not establish that every user had registered each method.
- Some authentication registration monitoring features required a premium licence.
- The dedicated administrator could not access certain authentication policy settings because of insufficient role permissions.
- Custom Conditional Access policies could not be created with the tenant's current licence.
- The exercises were carried out manually; they do not represent an automated enterprise HR-to-IAM workflow.

These limitations are documented rather than presented as completed capabilities.

## Skills Demonstrated

- Microsoft Entra ID user and group administration.
- Role and permission awareness.
- Joiner, Mover and Leaver processes.
- Group-based access management.
- Authentication methods assessment.
- Temporary Access Pass administration.
- Microsoft Authenticator registration.
- Conditional Access policy design.
- Security assessment and change planning.
- Troubleshooting and technical documentation.
- Entra sign-in log and audit log investigation.

## Project Scope

This is a practical learning and demonstration lab. It is not a production deployment or a claim of enterprise-scale implementation.

The purpose is to demonstrate a sound administrative approach: understand the requirement, inspect the existing configuration, make controlled changes, verify the result and document the outcome.

## Further Development

Planned areas for future development include:

- Microsoft Graph automation.
- Enterprise applications and Single Sign-On (SSO).
- Privileged Identity Management and identity governance, subject to licensing.

## Author

**Augustine Osagie**

GitHub: https://github.com/Ighobaby

Portfolio: https://ighobaby.github.io/D_A_Portfolio/
