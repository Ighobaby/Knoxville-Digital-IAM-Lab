# Group Ownership and Access Governance

## 1. Overview

This exercise investigates ownership and accountability across departmental security groups in the Knoxville Digital Ltd Microsoft Entra environment.

The objective is to identify groups without designated owners and demonstrate how ownership can improve access governance.

## 2. Initial Audit Findings

The initial audit identified five departmental security groups with no designated owners.

| Group | Direct members | Initial owners |
|---|---:|---:|
| SG-Finance | 3 | 0 |
| SG-HR | 2 | 0 |
| SG-IT | 2 | 0 |
| SG-Sales | 2 | 0 |
| SG-Operations | 1 | 0 |

## 3. Business Risk

Groups without designated owners may lack clear accountability for:

- Reviewing membership.
- Approving appropriate membership changes.
- Identifying outdated access.
- Maintaining departmental access records.

The absence of owners is a governance weakness. It does not, by itself, prove that unauthorised access exists.

## 4. Finance Group Ownership Improvement

### Group

SG-Finance

### Assigned Owner

Michael Brown

### Business Justification

Michael Brown's recorded job title is Finance Manager.

For this lab exercise, he was selected as the proposed accountable owner for the Finance departmental security group.

### Implementation

1. Opened SG-Finance in Microsoft Entra.
2. Navigated to Owners.
3. Selected Michael Brown.
4. Added him as a group owner.
5. Refreshed the group ownership page.
6. Verified that Michael Brown appeared in the owners list.

### Observed Result

| Attribute | Result |
|---|---|
| Group | SG-Finance |
| Owner | Michael Brown |
| Owner count after change | 1 |
| Verification | Successful |

## 5. Operations Group Ownership Improvement

### Group

SG-Operations

### Proposed Owner

Robert Clark

### Business Justification

Robert Clark's recorded job title is Operations Manager.

For this simulated organisation, the Operations Manager is considered a suitable candidate for departmental group ownership, subject to business approval.

### Implementation and Verification

Robert Clark was assigned as an owner of SG-Operations.

The ownership assignment was verified in Microsoft Entra.

### Governance Outcome

The Operations group now has a designated owner, improving accountability for departmental group membership.


 

## 6. Important Security Distinction

A group owner is responsible for managing a particular group.

A Microsoft Entra directory administrator has broader administrative permissions.

Group ownership does not automatically make someone a Global Administrator or grant them all directory privileges.

## 7. Conclusion

The initial audit identified an ownership gap across all five departmental security groups.

The lab successfully assigned Michael Brown as the owner of SG-Finance and verified the change.

 