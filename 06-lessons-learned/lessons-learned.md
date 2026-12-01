
# Lessons Learned

## 1. Overview

Working on Scenario 2 gave me practical experience with Microsoft Entra ID, Privileged Identity Management (PIM), Microsoft 365 and SharePoint permissions.

During this exercise, I worked through administrator role activation, MFA verification, access testing, SharePoint group permissions and temporary access removal.

The practical activities helped me understand how identity and access management controls work together to protect organisational resources.

## 2. Key Lessons Learned

### 2.1 Privileged Access Management

I learned the importance of assigning administrator roles as eligible rather than providing permanent privileged access.

I tested Sarah's SharePoint Administrator role activation and deactivation and observed how access to the Admin Centre changed during the activation process.

This helped me understand why administrator access should only be available when required.

### 2.2 Multi-Factor Authentication

I used the Microsoft Authenticator app to complete number-matching verification during Sarah's sign-in.

This helped me understand how MFA adds another layer of protection to user authentication.

### 2.3 SharePoint Permissions

I worked with SharePoint groups, including Owners, Members and Visitors, and tested user access to Project Phoenix resources.

One important finding was that Sarah had Full Control access to the confidential library. This highlighted the importance of checking effective permissions and applying the principle of least privilege.

### 2.4 Access Removal

I also worked through access removal activities, including a former employee account and temporary OneDrive access.

This helped me understand why access must be reviewed and removed when it is no longer required.

## 3. Challenges and Limitations

During the practical exercise, I identified several areas that require further attention:

- **PIM Approval:** Approval was not enabled in the lab, so the approval workflow could not be demonstrated.
- **Conditional Access:** The administrator Conditional Access policy remained in Report-only mode and was not enforcing access restrictions.
- **Confidential Library Permissions:** Sarah had Full Control access to the confidential library. Further investigation is required to confirm whether this permission was appropriate.
- **Access Governance:** Regular access reviews were not demonstrated as part of the practical exercise.

These findings helped me understand that configuring a security control does not automatically mean that every security requirement has been fully validated.

## 4. Areas for Improvement

Based on my practical experience, I would recommend the following improvements:

1. Enable an approval workflow for privileged role activation where required by organisational policy.
2. Review Conditional Access policies and test them before moving from Report-only to enforcement.
3. Review Sarah's Full Control permission and reduce access if it is not required.
4. Conduct regular reviews of administrator roles and SharePoint group memberships.
5. Ensure temporary and former employee access is removed when no longer required.
6. Maintain audit records to support access reviews and security investigations.

## 5. What I Learned from This Project

This project helped me understand that identity security involves more than creating users and assigning permissions.

It is important to check what access a user actually has, understand how privileged roles are activated, and confirm that access is removed when it is no longer needed.

I also learned to look beyond the successful configuration of a setting and consider whether the control is actually working as expected.

## 6. Final Reflection

One of the most useful parts of this exercise was testing Sarah's access before, during and after privileged role activation. It helped me see the difference between having an eligible administrator role and having that role actively assigned.

I also found the SharePoint permission testing valuable because it showed me how group membership and individual permissions can affect what a user is able to access.

The exercise highlighted areas that I would investigate further in a real organisation, particularly excessive permissions, privileged access approval and Conditional Access enforcement.

Overall, this practical work improved my understanding of identity security and gave me more confidence working with Microsoft Entra ID, PIM and SharePoint access management.

## 7. Supporting Evidence

The following screenshots provide evidence of selected practical activities and findings from Scenario 2.

### 7.1 MFA Verification

![Sarah Authenticator Setup](../screenshots-sanitised/04-Sarah-Authenticator-Setup.png)

![Sarah Sign-in MFA Evidence](../screenshots-sanitised/06-Sarah-Fernando-SignIn-MFA-Evidence.png)

### 7.2 Privileged Role Activation and Deactivation

![Access Denied Before Activation](../screenshots-sanitised/16-Sarah-Admin-Centre-Access-Denied-Before-Activation.png)

![SharePoint Administrator Activation Success](../screenshots-sanitised/17-Sarah-SharePoint-Admin-Activation-Success.png)

![SharePoint Administrator Deactivation Success](../screenshots-sanitised/27-Sarah-SharePoint-Administrator-Deactivation-Success.png)

### 7.3 SharePoint Permissions

![Confidential Library Full Control](../screenshots-sanitised/14-Sarah-Confidential-Library-Full-Control.png)

![Project Phoenix SharePoint Permissions](../screenshots-sanitised/20-ProjectPhoenix-SharePoint-Permissions.png)

### 7.4 Access Removal and Audit Evidence

![Temporary OneDrive Access Removed](../screenshots-sanitised/05-OneDrive-Temporary-Access-Removed.png)

![Entra Audit Logs](../screenshots-sanitised/05-Entra-Audit-Logs.png)

### 7.5 Conditional Access Limitation

![Admin Conditional Access Report Only Sign-in Results](../screenshots-sanitised/03-Admin-CA-Report-Only-SignIn-Results.png)

