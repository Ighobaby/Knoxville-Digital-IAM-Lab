# IAM-TEST-002 — Group Membership Administration

## 1. Test Overview

| Field | Details |
|---|---|
| Test ID | IAM-TEST-002 |
| Organisation | Knoxville Digital Ltd |
| Administrator | Knoxville Lab Administrator |
| Role under review | User Administrator |
| Target group | SG-Finance |
| Group type | Security |
| Membership type | Assigned |
| Test type | Add and remove group member |
| Result | PASS |

## 2. Business Scenario

An administrator needs to manage employee membership of departmental security groups.

Group membership can determine which organisational resources an employee is authorised to access.

This test evaluates whether the dedicated administrator can add and remove a user from a departmental security group.

## 3. Objective

Verify that the dedicated administrator can:

- Locate an existing directory user.
- Add the user to a security group.
- Remove the user from the group.
- Verify the final membership state.

## 4. Test Procedure

1. Signed in using the dedicated Knoxville Lab Administrator account.
2. Opened Microsoft Entra admin centre.
3. Navigated to Groups and opened SG-Finance.
4. Opened the Members section.
5. Searched for James Wilson.
6. Successfully added James Wilson to SG-Finance.
7. Subsequently removed James Wilson.
8. Refreshed the membership list and verified the final state.

## 5. Test Results

| Test action | Actual result |
|---|---|
| Locate James Wilson | Successful |
| Add James Wilson | Successful |
| Remove James Wilson | Successful |
| Verify final membership | Successful |
| Original membership restored | Yes |

## 6. Final Membership Verification

The group returned to its original membership:

- Aisha Bello
- Grace Adeyemi
- Michael Brown

James Wilson was no longer a member.

The final direct membership count was restored to three.

## 7. Security Considerations

- James Wilson was used as a temporary test account.
- The membership change was reversed immediately after the test.
- No permanent access change was intended.
- Group membership can grant access to connected resources; changes should always have an approved business justification in a production environment.

## 8. Evidence

Screenshots:

- Screenshot 1: SG-Finance membership before the test.
- Screenshot 2: Successful addition of the test account,
- Screenshot 3: Final membership list after removal.


## 9. Conclusion

PASS — The dedicated administrator successfully performed both group membership operations.

The test demonstrates working group membership administration in the Knoxville Digital Ltd lab environment.

This confirms the observed capability of the tested account in this tenant. It does not establish that every User Administrator assignment has identical permissions in every Microsoft Entra environment.