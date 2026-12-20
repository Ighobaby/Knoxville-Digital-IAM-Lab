# Mover Process – Department Transfer

## Project
Knoxville Digital Ltd – Microsoft Entra ID IAM Lab

## Exercise ID
IAM-JML-002

## Scenario
Sophie Martin transfers from the Sales department to the Finance department. Her identity information and departmental group access must be updated to reflect her new responsibilities.

## Objective
Demonstrate the Mover stage of Identity Lifecycle Management.

## Starting State

- Department: Sales
- Job title: Sales Manager
- Group membership: SG-Sales
- Account status: Enabled

## Implementation

### 1. Remove previous access
Removed Sophie Martin from the SG-Sales security group.

### 2. Update employee information
Changed her Entra ID profile:

- Department: Finance
- Job title: Finance Analyst

### 3. Assign new departmental access
Added Sophie Martin to the SG-Finance security group.

## Verification

Confirmed:
- Sophie no longer appears in SG-Sales.
- Her department is Finance.
- Her job title is Finance Analyst.
- Sophie appears in SG-Finance.

## Expected Result
The employee should retain her existing identity while her organisational information and group-based access are updated to reflect her new department.

## Actual Result
The old Sales group membership was removed, employee information was updated and Finance group membership was successfully assigned.

## Security Considerations
- Old departmental access should be removed when no longer required.
- New access should be based on the employee's new responsibilities.
- Group membership does not independently prove access to specific applications or resources.
- The transfer should be supported by an authorised HR or management request in a real organisation.

## Skills Demonstrated
- Microsoft Entra ID user administration
- Department and job-title updates
- Security group membership management
- Access removal and reassignment
- Identity lifecycle management
- Least-privilege awareness