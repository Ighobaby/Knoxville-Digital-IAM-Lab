# Knoxville Digital Ltd
## Microsoft Entra ID — Tenant Baseline Audit

### 1. Project Overview

This project involves administering and auditing a simulated company's Microsoft Entra ID environment.

The organisation used for this practical lab is Knoxville Digital Ltd.

The objective is to develop practical skills in Identity and Access Management (IAM), including identity administration, group management, access control, privileged role management, identity governance and automation.

### 2. Environment Overview

| Property | Observed configuration |
|---|---|
| Identity platform | Microsoft Entra ID |
| Licence | Microsoft Entra ID Free |
| Users | 13 |
| Security groups | 5 |
| Applications | 0 |
| Devices | 0 |
| On-premises synchronisation | Disabled |

The environment currently uses cloud-based identities.

### 3. Departmental Structure

The organisation has five departmental security groups:

- SG-Finance
- SG-HR
- SG-IT
- SG-Sales
- SG-Operations

All five groups were observed to use Security group type and Assigned membership.

### 4. Group Membership Audit

| Group | Members | Owners |
|---|---:|---:|
| SG-Finance | 3 | 0 |
| SG-HR | 2 | 0 |
| SG-IT | 2 | 0 |
| SG-Sales | 2 | 0 |
| SG-Operations | 1 | 0 |
| **Total** | **10** | **0** |

### 5. User Account Audit

Ten departmental employee accounts were inspected.

All ten accounts were enabled and had the Member user type.

No directory roles were assigned to these ten departmental employees.

The remaining three identities included the everyday account used by the lab operator and a separate administrative account. These were inspected independently.

### 6. Administrative Identity Audit

The dedicated account, Knoxville Lab Administrator, was found to have the following directly assigned built-in directory roles:

- User Administrator — Directory scope.
- Dynamics 365 Administrator — Directory scope.

The everyday account used by the lab operator was found to have the Global Administrator role directly assigned.

### 7. Initial Findings

**IAM-001: Departmental Security Groups Have No Designated Owners**

All five departmental security groups had zero designated owners.

This presents an access governance and accountability concern.

**IAM-002: Dynamics 365 Administrative Permission Requires Justification**

The dedicated identity administrator account has the Dynamics 365 Administrator role. Its business justification has not yet been established.

**IAM-003: Excessive Privilege on Everyday Account**

The everyday account has Global Administrator privileges.

This creates a privileged identity separation concern and should be reviewed against the principle of least privilege.

### 8. Audit Limitations

This audit reflects the configuration observed during the practical exercise.

The absence of assigned directory roles does not establish that a user has no access to company resources. Access through groups, applications and other mechanisms requires separate investigation.

Premium Microsoft Entra capabilities have not been assumed to be available or implemented.

### 9. Next Steps

1. Verify the operational capabilities of the dedicated administrator account.
2. Review administrative role assignments against business responsibilities.
3. Investigate departmental group ownership.
4. Practise user lifecycle management.
5. Implement and test appropriate access control configurations.
6. Explore Microsoft Graph automation.
7. Document practical results, screenshots and troubleshooting evidence.