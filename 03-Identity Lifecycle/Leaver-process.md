# Leaver Process – Employee Offboarding

## Project
Knoxville Digital Ltd – Microsoft Entra ID IAM Lab

## Exercise ID
IAM-JML-003

## Scenario
Robert Clark, Operations Manager, leaves Knoxville Digital Ltd. His account and departmental access must be disabled and secured to prevent continued access to organisational resources.

## Objective
Demonstrate the Leaver stage of Identity Lifecycle Management.

## Starting State

- Employee: Robert Clark
- Department: Operations
- Job title: Operations Manager
- Account status: Enabled
- Group membership: SG-Operations

## Implementation

### 1. Disable the user account
Changed the account status from Enabled to Disabled.

### 2. Remove departmental group access
Removed Robert Clark from the SG-Operations security group.

### 3. Revoke sign-in sessions
Successfully executed the Revoke sessions action in Microsoft Entra ID.

## Verification

Confirmed:
- Account status displays Disabled.
- Robert no longer appears in SG-Operations.
- Entra confirmed successful session revocation.

## Expected Result
The former employee should be prevented from initiating new sign-ins, removed from the relevant departmental group and have supported refresh-token sessions invalidated.

## Actual Result
All three actions completed successfully.

The user account was retained rather than deleted, preserving the lab identity and its administrative audit context.

## Security Considerations
- Account disablement blocks new sign-ins but does not necessarily terminate every existing application session immediately.
- Session revocation invalidates refresh tokens; already-issued access tokens may remain valid until expiry.
- Real offboarding should also include application-specific access, assigned roles, devices, credentials, licences, mailbox and data-retention requirements.
- Account deletion should follow the organisation's retention and evidence-preservation policies.
- Offboarding actions should be supported by an authorised departure request.

## Lab Limitations
This exercise demonstrates manual offboarding in Microsoft Entra ID Free. It does not implement an automated HR-driven leaver workflow.

## Evidence
Screenshots:
1. Robert Clark's Overview page showing Disabled status, with identifiers redacted.
2. SG-Operations Members page showing Robert's absence.
3. Successful session-revocation confirmation.

## Skills Demonstrated
- Microsoft Entra ID user administration
- Account disablement
- Security group membership removal
- Session revocation
- Identity lifecycle management
- Employee offboarding
- Access security and least-privilege awareness