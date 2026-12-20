# IAM-TEST-001 — Dedicated Administrator Read-Access Test

## 1. Test Overview

| Field | Details |
|---|---|
| Test ID | IAM-TEST-001 |
| Test name | Dedicated Administrator Read-Access Test |
| Organisation | Knoxville Digital Ltd |
| Account tested | Knoxville Lab Administrator |
| Assigned role under review | User Administrator |
| Role assignment scope | Directory |
| Target account | Aisha Bello |
| Test type | Read-only access verification |
| Status | Completed — Passed |

## 2. Business Scenario

Knoxville Digital Ltd uses a dedicated administrative identity for managing employee accounts.

Before relying on this account for identity administration, its ability to access employee identity records must be verified.

## 3. Objective

Confirm that the dedicated administrator can sign in to the Microsoft Entra admin centre and view an employee's identity profile.

No employee account settings were changed during this test.

## 4. Test Procedure

1. Signed in using the dedicated Knoxville Lab Administrator account.
2. Opened Microsoft Entra admin centre.
3. Navigated to Identity → Users → All users.
4. Located and opened the Aisha Bello user profile.
5. Reviewed the available identity and account information.

## 5. Observed Results

| Test item | Observed result |
|---|---|
| Sign-in to Entra admin centre | Successful |
| Employee profile access | Successful |
| User type | Member |
| Account enabled | Yes |
| Department | Finance |
| Job title | Finance Analyst |
| Group memberships | 1 |
| Assigned directory roles | 0 |
| Assigned licences | 0 |
| On-premises synchronisation | Disabled |

The profile was accessible and the listed identity information was visible.

A portal notification indicated that premium licensing is required to view monitoring information. This did not prevent access to the employee's basic identity profile.

## 6. Expected vs Actual Result

**Expected:** The dedicated administrator should be able to access and view employee identity profiles.

**Actual:** The administrator successfully opened the employee profile and viewed the available identity information.

**Result:** PASS — read access confirmed.

## 7. Security and Licensing Notes

- This test confirms profile visibility only. It does not independently verify every permission available to the User Administrator role.
- No user information was edited.
- Monitoring information was restricted by the tenant's licensing level.
- No conclusion is made about premium identity governance or monitoring features.

## 8. Evidence

- Screenshot 1: Entra admin centre showing the signed-in administrator account (redacted).
- Screenshot 2: Employee profile showing basic identity information (redacted).

Screenshots must not expose real email addresses, object IDs, tenant IDs, passwords, authentication codes or other sensitive information.

## 9. Conclusion

The dedicated Knoxville Lab Administrator account successfully authenticated to Microsoft Entra and accessed an employee identity profile.

This provides evidence that the account has working read access to user records.

A separate controlled test is required before claiming that user-management operations have been verified.

## 10. Group Membership Verification

### Objective

Verify that the dedicated administrator can inspect an employee's group membership.

### Test Subject

Aisha Bello — Finance Analyst.

### Observed Result

| Attribute | Result |
|---|---|
| Group name | SG-Finance |
| Group type | Security |
| Membership type | Assigned |
| Source | Cloud |

### Interpretation

The employee is a member of the expected departmental security group.

The group uses manually assigned membership and is managed directly in Microsoft Entra ID.

### Conclusion

PASS — The dedicated administrator successfully accessed the employee's group membership information.

This confirms group membership visibility. It does not yet establish that the administrator can add or remove group members.