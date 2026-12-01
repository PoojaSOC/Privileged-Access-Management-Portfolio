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

Sarah was configured with an eligible assignment through Microsoft Entra PIM. This means the role is available for her to activate when required rather than remaining permanently active.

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

### Evidence – Project Phoenix Access

![Project Phoenix SharePoint Permissions](../screenshots-sanitised/20-ProjectPhoenix-SharePoint-Permissions.png)

![Project Phoenix Group Members](../screenshots-sanitised/21-ProjectPhoenix-Microsoft365-Group-Members.png)

## 6. Confidential Document Library

A separate library called **Executive Confidential Documents** was used for sensitive project documents.

The intended permission design is:

| User or group | Intended permission |
|---|---|
| SG-ProjectPhoenix-Owners | Full Control |
| Approved executive users | Approved access |
| SG-ProjectPhoenix-Members | No access |
| SG-ProjectPhoenix-Visitors | No access |
| External users | No access |

Permission inheritance was separated for this library so that ordinary project members and visitors would not automatically receive access to confidential documents.

### Evidence – Confidential Document Library

![Unique Library Permissions](../screenshots-sanitised/Exercise8_01_Unique_Permissions.png)

![Executive User Access](../screenshots-sanitised/Exercise8_02_Executive_Access.png)

## 7. Access Flow

Sarah uses her standard account for everyday work. When she needs to manage SharePoint, she can request activation of her eligible SharePoint Administrator role through PIM.

During activation, she must complete the required MFA verification and provide a reason for needing access. The role is available for up to two hours. After that, the temporary administrator access is deactivated.

This approach helps avoid giving Sarah permanent administrator access when she only needs it occasionally.

The access-flow diagram will show how these identities, groups, roles and resources are connected.
![Sarah's Privileged Access Flow](./access-flow-diagram.png)

## 8. Design Considerations

While working on this project, I focused on keeping administrator access separate from normal user access.

I used PIM so Sarah could activate the SharePoint Administrator role only when she needed it. MFA, justification and a two-hour activation limit were included to add extra security.

I also used separate security groups to manage Project Phoenix access. The Executive Confidential Documents library had its own permissions so ordinary project members and visitors could not automatically access sensitive information.

These settings helped me understand how least privilege can be applied in a Microsoft Entra ID and SharePoint environment.
