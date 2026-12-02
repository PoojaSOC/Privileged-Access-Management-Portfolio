# Identity Design – Controlled Privileged Access and SharePoint Administration

## 1. Overview

This project looks at how administrator access can be managed without giving a support engineer permanent privileges.

Sarah Fernando is a Senior IT Support Engineer. She needs to perform SharePoint administration tasks from time to time, including setting up Project Phoenix and managing access to its documents.

I used Microsoft Entra ID and Privileged Identity Management (PIM) to manage her temporary administrator access. I also worked with security groups to organise access to the SharePoint site and its confidential document library.

## 2. User Identity

The support account used in this scenario is:

| Field | Details |
|---|---|
| Name | Sarah Fernando |
| Department | IT Operations |
| Job title | Senior IT Support Engineer |
| Account type | Standard user |
| Administrative role | SharePoint Administrator |
| PIM assignment | Eligible |
| Permanent active administrator access | Not intended |

Sarah Fernando was created as a standard user in Microsoft Entra ID. Her account is used for normal activities, while SharePoint Administrator access is managed separately through PIM. This allows her to request temporary administrator access when required.

### Evidence

![Sarah Fernando User Account](../screenshots-sanitised/01-Sarah-Fernando-User-Created.png)

## 3. Security Groups

I created five security groups to organise administrator and resource access.

| Group name | Purpose |
|---|---|
| SG-PIM-SharePoint-Admins | Group for the privileged SharePoint administration design |
| SG-ProjectPhoenix-Owners | Manages Project Phoenix site ownership |
| SG-ProjectPhoenix-Members | Provides access for project team members |
| SG-ProjectPhoenix-Visitors | Provides read-only project access |
| SG-OneDrive-Support | Supports the controlled OneDrive access process |

The groups have separate purposes so that administrator access is not mixed with normal project permissions.


### Evidence – Security Groups

The screenshots below show the security groups I created in Microsoft Entra ID for privileged administration and Project Phoenix access.

![Security Groups Overview](../screenshots-sanitised/02-Security-Groups-Overview.png)

![Security Group Details](../screenshots-sanitised/03-Security-Group-Details.png)


## 4. Privileged Role Design

The privileged role used in this scenario is SharePoint Administrator.

To manage administrator access, I used the security group `SG-PIM-SharePoint-Admins` in Microsoft Entra ID. Sarah Fernando was added to this group, and the group was assigned the eligible SharePoint Administrator role through Privileged Identity Management (PIM).

This setup allows Sarah to activate administrator access when she needs to perform SharePoint administration tasks instead of having permanent active administrator privileges.

The activation settings configured in the lab were:

| Setting | Lab configuration |
|---|---|
| Role | SharePoint Administrator |
| Assignment type | Eligible |
| Maximum activation duration | 2 hours |
| MFA | Required |
| Justification | Required |
| Approval | Not enabled |
| Notifications | Enabled |

Approval was not enabled in this lab configuration. The activation requirements included MFA and justification.
### Evidence – Privileged Access Management

![PIM SharePoint Role Settings](../screenshots-sanitised/10-PIM-SharePoint-Role-Settings.png)

![Sarah Eligible SharePoint Administrator Assignment](../screenshots-sanitised/11-Sarah-Eligible-SharePoint-Admin.png)

## 5. Project Phoenix Access Design

Project Phoenix uses separate groups for site ownership, project membership and visitor access.

| SharePoint permission | Group | Intended access |
|---|---|---|
| Owners | SG-ProjectPhoenix-Owners | Full Control |
| Members | SG-ProjectPhoenix-Members | Edit |
| Visitors | SG-ProjectPhoenix-Visitors | Read |

These groups provide a way to manage access based on each user's responsibilities.

Sarah's temporary SharePoint Administrator role is separate from her permissions as a Project Phoenix site user. Having the administrator role should not automatically give her unnecessary access to project documents.

### Sarah Fernando's Group Membership

Sarah Fernando was added as a direct member of `SG-ProjectPhoenix-Members`. This gives her normal Project Phoenix site access according to the permissions assigned to the Members group.

Her privileged SharePoint Administrator access is managed separately through the `SG-PIM-SharePoint-Admins` group using Microsoft Entra PIM.

### Evidence – Project Phoenix Access

![Project Phoenix SharePoint Permissions](../screenshots-sanitised/20-ProjectPhoenix-SharePoint-Permissions.png)

![Project Phoenix Group Members](../screenshots-sanitised/21-ProjectPhoenix-Microsoft365-Group-Members.png)

## 6. Confidential Document Library

A separate library called **Executive Confidential Documents** was used for sensitive project documents.
The intention was to restrict access to authorised users and prevent ordinary Project Phoenix members and visitors from accessing confidential information.

The intended permission design is:

| User or group | Intended permission |
|---|---|
| SG-ProjectPhoenix-Owners | Full Control |
| Approved executive users | Approved access |
| SG-ProjectPhoenix-Members | No access |
| SG-ProjectPhoenix-Visitors | No access |
| External users | No access |

Permission inheritance was separated for this library so that ordinary project members and visitors would not automatically receive access to confidential documents.

### Practical Observation

During the practical exercise, I found that Sarah Fernando had Full Control access to the confidential library.

This finding highlighted the importance of reviewing individual permissions and checking whether users have more access than they need.

Sarah's Full Control permission should be reviewed to confirm whether it is appropriate for her responsibilities.

### Evidence – Confidential Document Library

![Unique Library Permissions](../screenshots-sanitised/Exercise8_01_Unique_Permissions.png)

![Executive User Access](../screenshots-sanitised/Exercise8_02_Executive_Access.png)

![Sarah's Confidential Library Full Control](../screenshots-sanitised/14-Sarah-Confidential-Library-Full-Control.png)


## 7. Access Flow

Sarah uses her standard account for everyday work. When she needs to perform SharePoint administration tasks, she can activate her eligible SharePoint Administrator role through Microsoft Entra Privileged Identity Management (PIM).

The administrator role is managed through the `SG-PIM-SharePoint-Admins` security group. During activation, Sarah must complete the required MFA verification and provide a justification explaining why she needs administrator access.

The maximum activation duration configured in the lab is two hours. Sarah can also deactivate the role earlier when she has completed her administrative tasks.

This approach helps reduce permanent administrator access and allows privileged permissions to be used only when required.

The access-flow diagram below illustrates how the user identity, security groups, privileged role and SharePoint resources are connected.

### Evidence – Privileged Access Flow

![Sarah's Privileged Access Flow](./access-flow-diagram.png)

## 8. Design Considerations

While working on this project, I focused on keeping administrator access separate from normal user access.

I used Microsoft Entra PIM to manage Sarah's eligible SharePoint Administrator role through the `SG-PIM-SharePoint-Admins` security group. This allowed her to activate administrator access when required instead of having permanent active privileges.

MFA, justification and a two-hour maximum activation duration were included in the PIM settings to add extra security.

I also used separate security groups to manage Project Phoenix access. Sarah's membership in the Project Phoenix Members group was separate from her privileged administrator access.

The Executive Confidential Documents library had its own permissions so that ordinary project members and visitors would not automatically receive access to sensitive information.

During testing, I identified that Sarah had Full Control access to the confidential library. This highlighted the importance of reviewing permissions and checking whether users have more access than they need.

These activities helped me understand how least privilege can be applied in a Microsoft Entra ID and SharePoint environment.
