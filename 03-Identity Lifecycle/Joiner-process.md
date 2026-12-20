# Joiner Process – New Employee Provisioning

## Project
Knoxville Digital Ltd – Microsoft Entra ID IAM Lab

## Exercise ID
IAM-JML-001

## Scenario
A new Finance Analyst, Olivia Carter, joins Knoxville Digital Ltd. The IT administrator must create her identity, configure her employee details and grant access through the appropriate departmental security group.

## Objective
Demonstrate the Joiner stage of Identity Lifecycle Management (JML): Joiner, Mover and Leaver.

## Implementation

### 1. Create the employee identity
Created a new cloud-only user account in Microsoft Entra ID with the following configuration:

- Display name: Olivia Carter
- User type: Member
- Department: Finance
- Job title: Finance Analyst
- Account status: Enabled

### 2. Configure group membership
Added Olivia Carter to the existing `SG-Finance` security group.

### 3. Verify the result
Confirmed that Olivia appeared in the SG-Finance Members list.

The account initially had no group memberships and no assigned directory roles. The Finance group was subsequently assigned.

## Expected Result
The new employee should have an enabled Entra ID identity, accurate departmental information and membership of the appropriate Finance security group, without unnecessary administrative privileges.

## Actual Result
Successful.

- User account created.
- Account enabled.
- Department and job title configured.
- Finance group membership successfully assigned.
- No administrative roles assigned.

## Security Considerations
- Access was assigned through group membership rather than individual administrative role assignment.
- The account was not granted unnecessary directory privileges.
- Generated credentials must remain confidential.
- Group membership alone does not prove access to a particular application or resource. Those permissions require separate configuration and testing.

## Lab Limitations
This exercise used Microsoft Entra ID Free. No premium licensing or automated provisioning workflow was required for the basic user creation and group membership tasks.

## Evidence
Screenshots:
1. Olivia Carter's Overview page, with personal identifiers redacted.
2. SG-Finance Members page showing Olivia's membership.

## Skills Demonstrated
- Microsoft Entra ID user administration
- New employee identity provisioning
- Departmental identity configuration
- Security group membership management
- Least-privilege awareness
- Identity lifecycle management fundamentals