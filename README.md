# Azure-lab
# ☁️ Azure AD (Microsoft Entra ID) Home Lab

## Overview
Built a fully functional Azure Active Directory (Microsoft Entra ID) 
environment to simulate real enterprise cloud identity management. 
This lab covers user management, RBAC, SSPR, and Conditional Access 
— core skills for IT Support and AZ-104 exam.

---

## 🖥️ Environment
| Component | Details |
|---|---|
| Platform | Microsoft Azure |
| Tenant | sushilit.onmicrosoft.com |
| Licence | Microsoft Entra ID P1 (Trial) |
| Tools | Azure Portal, Microsoft Entra ID |

---

## 👥 Users Created
| Display Name | Username | Department | Role |
|---|---|---|---|
| Alex Turner | alexturner@sushilit.onmicrosoft.com | IT | Helpdesk Administrator |
| Emma HR | emmahr@sushilit.onmicrosoft.com | HR | User Administrator |
| Mike Finance | mikefinance@sushilit.onmicrosoft.com | Finance | Reader |

---

## 👥 Security Groups
| Group Name | Type | Members |
|---|---|---|
| IT-Support-Team | Security | Alex Turner |
| HR-Team | Security | Emma HR |
| Finance-Team | Security | Mike Finance |

---

## 🔐 RBAC Role Assignments
| User | Role | Access Level |
|---|---|---|
| Alex Turner | Helpdesk Administrator | Reset passwords, manage users |
| Emma HR | User Administrator | Create/delete users and groups |
| Mike Finance | Reader | View only — no changes |

---

## 🔑 Self-Service Password Reset (SSPR)
| Setting | Value |
|---|---|
| SSPR Enabled | All users |
| Methods required | 1 |
| Methods available | Security questions, Email |
| Licence required | Microsoft Entra ID P1 |

---

## 🛡️ Conditional Access Policy

### Policy: Require-MFA-All-Users
| Setting | Value |
|---|---|
| Users | All users |
| Target resources | All cloud apps |
| Grant | Require MFA |
| Policy state | Report-only |

> Policy set to Report-only for lab safety — in production 
> this would be set to On with admin account excluded.

---

## 🎯 Key Tasks Completed
- Created users with job titles and departments
- Assigned RBAC roles following least privilege principle
- Created security groups and added members
- Reset user password and communicated securely
- Blocked/disabled a user account
- Configured SSPR for self-service password reset
- Created Conditional Access policy requiring MFA

---

## 💡 Interview Talking Points

**RBAC:**
> "I assigned roles based on least privilege — 
> Helpdesk Admin for IT support, Reader for Finance, 
> ensuring users only have access they need."

**SSPR:**
> "I configured Self-Service Password Reset reducing 
> helpdesk tickets by allowing users to reset their 
> own passwords securely."

**Conditional Access:**
> "I created a Conditional Access policy requiring MFA 
> for all users across all cloud apps, set to 
> Report-only first to monitor impact before enforcing."

---

## 📸 Screenshots
| Screenshot | Description |
|---|---|
| users_list.PNG | All users created |
| groups_list.PNG | Security groups |
| alex_turner_profile.PNG | User profile with assigned role |
| helpdesk_admin_assignment.PNG | RBAC role assignment |
| password_reset.PNG | Password reset for Emma HR |
| sspr_enabled.PNG | SSPR configuration |
| conditional_access_overview.PNG | CA overview page |
| conditional_access_policy.PNG | MFA policy created |

---

## 📅 Next Labs
- [ ] Azure Virtual Machines
- [ ] Azure Networking (VNet, NSG, Subnets)
- [ ] Microsoft Intune MDM
- [ ] Azure AD Connect (On-premise to Cloud sync)

---

## 👤 Author
**Sushil Sapkota**


---
