
# Business Requirements – Privileged Access and SharePoint Administration

## 1. Project Overview

This project focuses on managing administrator access in Microsoft 365 and making sure users only have the permissions they need.

The scenario involves Sarah Fernando, a Senior IT Support Engineer who sometimes needs to manage SharePoint. Instead of giving her permanent administrator access, I worked on using Microsoft Entra Privileged Identity Management (PIM) to provide temporary access when required.

I also worked on setting up permissions for a SharePoint site called Project Phoenix, restricting access to confidential documents and managing access to a former employee's OneDrive.

## 2. Business Scenario

Sarah needs to carry out several SharePoint administration tasks as part of her support responsibilities. These include creating the Project Phoenix site, managing its permissions and helping recover business documents from a former employee's OneDrive.

She does not need administrator access every day. Giving her a permanently active administrator role would create unnecessary security risks.

The requirement is to allow Sarah to activate temporary SharePoint Administrator access when needed. The planned activation controls include MFA verification, a reason for the request and a limited activation period.

## 3. Project Requirements

The following requirements were identified before starting the implementation:

- Sarah should have a standard user account when she is not performing administrative tasks.
- SharePoint Administrator should be assigned as an eligible role through PIM, rather than permanent active access.
- MFA and justification should be required when Sarah activates the role.
- The maximum activation period should be two hours.
- Approval should be enabled if a separate approver is available in the lab.
- Notifications and audit records should be available to track privileged activity.
- Project Phoenix access should be managed through separate security groups for owners, members and visitors.
- The confidential document library should only be accessible to authorised users.
- Former-employee OneDrive access should be temporary and removed after the recovery work.
- Conditional Access should require MFA for the intended administrative access while excluding the emergency access account.

## 4. Access Groups

I used separate groups for privileged administration and Project Phoenix access. The purpose of each group is listed below.

| Group name | Purpose |
|---|---|
| SG-PIM-SharePoint-Admins | Used for the privileged SharePoint administration design |
| SG-ProjectPhoenix-Owners | Manages the Project Phoenix site |
| SG-ProjectPhoenix-Members | Provides access to project content |
| SG-ProjectPhoenix-Visitors | Provides read-only project access |
| SG-OneDrive-Support | Supports the controlled OneDrive recovery process |

Separating these groups makes permission management easier and helps keep administrative access separate from normal project access.

## 5. Security Controls

The project uses the following planned security controls:

| Security control | Planned configuration |
|---|---|
| Privileged role | SharePoint Administrator through PIM |
| Assignment type | Eligible |
| Activation duration | Maximum two hours |
| MFA | Required |
| Justification | Required |
| Approval | If a separate approver is available |
| Notifications | Enabled |
| Permanent active access | Not allowed |
| Conditional Access | Report-only before any enforcement |
| Emergency access | Excluded from the learner policy |
| Audit records | Reviewed to track access and changes |

These are the intended security requirements. Actual configuration results and any limitations are documented separately in the implementation and validation sections.

## 6. Scope of Work

The practical work covers the following areas:

- Reviewing Sarah's user account and authentication readiness.
- Creating the required security groups.
- Configuring the SharePoint Administrator role through PIM.
- Testing access before, during and after role activation.
- Creating the Project Phoenix SharePoint site.
- Configuring owners, members and visitors permissions.
- Setting unique permissions on the confidential document library.
- Working through the former-employee OneDrive recovery process.
- Reviewing Conditional Access settings and audit records.

## 7. Expected Outcomes

By the end of the project, Sarah should be able to activate SharePoint Administrator access when required without having the role permanently active.

Project Phoenix users should only have the permissions needed for their responsibilities. Access to confidential documents should be restricted, and any temporary OneDrive access used for recovery should be removed once the task is complete.

The practical results, including access tests, findings and screenshots, are documented separately in this portfolio.

## 8. Lab Environment

The work was completed in a Microsoft 365 training environment using fictional accounts. The screenshots and results in this portfolio relate to that lab.

Where a feature was unavailable or a test could not be completed, I have documented the limitation rather than presenting it as a successful result.

## 9. Document Summary

This document defines the business problem, project requirements, planned security controls and expected outcomes for the Privileged Access and SharePoint Administration scenario.

The implementation and validation documents provide the practical results and explain any differences between the original requirements and what was achieved in the lab.
