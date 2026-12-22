# AUD-002 — Failed Self-Service Password Change Investigation

## 1. Investigation Overview

**Investigation ID:** AUD-002  
**Environment:** Knoxville Digital Ltd — Microsoft Entra ID Free  
**Investigation Date:** 16 December 2026  
**Investigation Type:** Audit log review and password troubleshooting  
**Affected Account:** Daniel Okoro

## 2. Objective

To investigate failed self-service password-change attempts, identify the recorded failure reason and establish whether a subsequent administrative action was performed on the affected account.

## 3. Initial Audit Evidence

The Microsoft Entra audit logs recorded four unsuccessful self-service password-change attempts.

| Field | Recorded Value |
|---|---|
| Activity | Change password (self-service) |
| Category | UserManagement |
| Initiated by | User |
| Affected account | Daniel Okoro |
| Status | Failure |
| Status reason | PasswordDoesnotComplyFuzzyPolicy |
| Date | 16 December 2026 |

## 4. Failure Analysis

The audit event recorded the reason:

`PasswordDoesnotComplyFuzzyPolicy`

This indicates that the proposed password did not satisfy Microsoft's password protection checks.

The evidence confirms that the password-change operations failed.

It does not establish:

- That the existing password was incorrect.
- That the account was compromised.
- That the account was locked.

## 5. Follow-up Administrative Action

A subsequent audit event was reviewed.

| Field | Recorded Value |
|---|---|
| Activity | Reset password (by admin) |
| Category | UserManagement |
| Initiated by | Administrator |
| Target account | Daniel Okoro |
| Status | Success |
| Status reason | Successfully completed reset. |
| Date | 16 December 2026 |
| Time | 12:48 PM |

The target account matches the user associated with the earlier failed self-service password-change attempts.

## 6. Investigation Timeline

| Sequence | Activity | Result |
|---|---|---|
| 1 | Self-service password change | Failure |
| 2 | Self-service password change | Failure |
| 3 | Self-service password change | Failure |
| 4 | Self-service password change | Failure |
| 5 | Administrator password reset for Daniel Okoro | Success |

## 7. Investigation Findings

1. Four failed self-service password-change attempts were recorded.
2. The recorded failure reason was `PasswordDoesnotComplyFuzzyPolicy`.
3. An administrator subsequently initiated a password reset.
4. The administrative reset targeted Daniel Okoro.
5. The administrator-initiated reset completed successfully.

## 8. Recommended Administrative Response

An IAM administrator should:

1. Explain that the proposed password did not satisfy password protection requirements.
2. Advise the user to choose a different, unique password that avoids predictable or commonly used patterns.
3. Verify that the user can sign in following the reset.
4. Confirm whether the issue has been resolved.
5. Document the outcome and retain the relevant audit evidence.

## 9. Investigation Conclusion

The audit records establish that Daniel Okoro experienced four failed self-service password-change attempts because the proposed password did not satisfy Microsoft's password protection checks.

An administrator subsequently performed a successful password reset for the same account.

The administrative reset succeeded. However, the available audit evidence does not confirm whether Daniel subsequently signed in successfully or whether the issue was fully resolved.

The investigation demonstrates the ability to identify failed identity operations, interpret audit failure reasons, trace administrative actions to affected accounts and recommend appropriate follow-up.

## 10. Skills Demonstrated

- Microsoft Entra audit log investigation.
- Password-change troubleshooting.
- Identification of audit failure reasons.
- Administrative password reset investigation.
- Actor and target identification.
- Investigation timeline construction.
- Evidence-based incident reporting.

## 11. Scope and Limitations

This investigation was performed in a fictional learning tenant using Microsoft Entra ID Free.

No production systems or real employee records were involved.

The investigation is based on the audit records available in the tenant. A successful administrator reset is not treated as proof of a subsequent successful user sign-in.