# Conditional Access Policy Design – Knoxville Digital Ltd

## 1. Purpose

This document records proposed Conditional Access policies for Knoxville Digital Ltd. The objective is to strengthen access security by applying controls based on user identity, application access and sign-in conditions.

**Environment:** Microsoft Entra ID Free  
**Implementation status:** Design and assessment only. Custom Conditional Access policies were not deployed because the tenant requires a qualifying premium licence.

## 2. Policy CA-001 – Finance MFA Outside Trusted Locations

**Scenario:** Finance employees must complete MFA when accessing company cloud resources from outside trusted locations.

| Setting | Proposed configuration |
|---|---|
| Policy name | CA001-Finance-MFA-Outside-Trusted-Locations |
| Users/groups | Include SG-Finance |
| Target resources | All company cloud applications |
| Condition | Locations: outside trusted locations |
| Grant control | Require multifactor authentication |
| Initial deployment mode | Report-only |
| Enforcement | After testing and approval |

**Expected result:** Finance employees accessing company resources outside trusted locations must complete MFA. If authentication succeeds and no other policy blocks access, access is granted.

## 3. Policy CA-002 – Privileged Account Protection

**Scenario:** Administrative accounts should receive stronger protection because they can make changes affecting the wider organisation.

| Setting | Proposed configuration |
|---|---|
| Users/groups | Privileged administrative roles |
| Target resources | All company cloud applications |
| Grant control | Require MFA |
| Additional consideration | Require a compliant or managed device where supported |
| Initial deployment mode | Report-only |

**Expected result:** Administrative sign-ins are subject to stronger authentication requirements. Device requirements would need suitable licensing and device-management infrastructure.

## 4. Policy CA-003 – Block Legacy Authentication

**Scenario:** Prevent sign-ins using legacy authentication protocols that cannot support modern authentication controls.

| Setting | Proposed configuration |
|---|---|
| Users/groups | All users, with carefully assessed emergency-account exclusions |
| Target resources | All company cloud applications |
| Condition | Client apps: legacy authentication clients |
| Grant control | Block access |
| Initial deployment mode | Report-only |

**Expected result:** Legacy authentication attempts are identified during testing. Blocking should only follow an assessment of business dependencies and potential disruption.

## 5. Deployment and Testing Approach

Before enforcing any policy:

1. Confirm the business requirement and obtain approval.
2. Review the users, groups and applications affected.
3. Confirm that affected users can complete the required authentication.
4. Start in report-only mode where available.
5. Review sign-in logs and investigate unexpected results.
6. Communicate changes to affected users.
7. Enable enforcement after approval.
8. Monitor failures and maintain a rollback plan.

## 6. Licensing and Implementation Limitations

The Knoxville Digital Ltd tenant uses Microsoft Entra ID Free. The Conditional Access portal indicated that a Microsoft Entra ID Premium licence is required to create and target custom policies.

The policies in this document are proposed designs. They have not been created, tested in report-only mode or enforced in the tenant.

Security Defaults remain enabled. They were not disabled to attempt an unsupported Conditional Access test.

## 7. Skills Demonstrated

- Conditional Access policy structure.
- User and group targeting.
- Location-based access conditions.
- MFA grant controls.
- Privileged account protection.
- Legacy authentication risk assessment.
- Report-only deployment planning.
- Change approval, testing and rollback planning.
- Understanding of licensing limitations.