# Access Review and Privileged Access Lifecycle

## 1. Purpose

The purpose of this section is to document access governance practices for managing user permissions and privileged access in a Microsoft 365 environment.

It focuses on reviewing access, managing administrator roles and ensuring that access is removed when it is no longer required.

## 2. Access Review Process

Access reviews help organisations confirm that users have the correct permissions to perform their job responsibilities.

The following activities are recommended:

- Review user access to Microsoft 365 groups and SharePoint sites.
- Check whether users still require their assigned permissions.
- Identify unnecessary or excessive permissions.
- Review privileged role assignments.
- Remove access that is no longer required.

**Recommendation:** Access reviews should be performed regularly and whenever an employee changes roles or leaves the organisation.

## 3. Privileged Access Lifecycle

Privileged access should be managed throughout the employee lifecycle.

### Access Request

Users should request privileged access when it is required for their responsibilities.

### Access Assignment

Administrator access should be assigned based on business requirements and the principle of least privilege.

### Role Activation

Eligible privileged roles should be activated only when required. Activation controls may include MFA, justification and a limited activation duration.

### Role Deactivation

Privileged access should be deactivated when the task is completed or when the access is no longer required.

## 4. Access Removal

Access must be reviewed and removed when an employee leaves the organisation or no longer requires access.

Recommended activities include:

- Remove unnecessary administrator role assignments.
- Remove users from relevant Microsoft 365 groups.
- Review and remove SharePoint permissions.
- Revoke access to organisational resources.
- Review OneDrive access and any temporary support permissions.
- Record the access removal activity for audit purposes.

## 5. Lab Evidence and Observations

The Scenario 2 practical exercise included privileged role activation and deactivation, SharePoint permission management and a former employee OneDrive support exercise.

These activities provided practical examples of access management and access removal considerations.

The confidential SharePoint library also revealed that Sarah had Full Control access. This requires further review to confirm whether the permission is appropriate.

## 6. Governance Recommendations

The following improvements are recommended:

- Conduct regular access reviews.
- Apply the principle of least privilege.
- Use eligible privileged access instead of permanent administrator access where appropriate.
- Require approval for privileged role activation where supported and required.
- Review administrator role assignments regularly.
- Remove access promptly when employees leave or change responsibilities.
- Maintain audit evidence of access changes and removal activities.

## 7. Governance Conclusion

While working on this scenario, I gained practical experience in managing privileged access, activating and deactivating administrator roles, and reviewing SharePoint permissions.

One important finding was that access needs to be reviewed carefully, even when a user has been given permission for a valid business reason. During the exercise, I identified that Sarah had Full Control access to the confidential SharePoint library. This highlighted the importance of checking whether users have more permissions than they actually need.

I also observed that approval was not enabled for privileged role activation and that the Conditional Access policy was configured in Report-only mode. These are areas I would recommend reviewing further before implementing the same configuration in a production environment.

Based on this exercise, my main recommendation is to conduct regular access reviews, apply the principle of least privilege and ensure that administrator access is removed when it is no longer required.

This project helped me understand that identity security is not just about assigning permissions. It is also about regularly checking access, identifying potential risks and making sure users only have the access they need to do their jobs.


## 8. Supporting Evidence

The following screenshots provide supporting evidence of the practical identity and access management activities completed during Scenario 2.

### 8.1 Privileged Access Management

**PIM Dashboard**

![PIM Dashboard](../screenshots-sanitised/01-PIM-Dashboard.png)

**Temporary Administrator Role Activation**

![Temporary Admin Role Activated](../screenshots-sanitised/02-Sarah-Temporary-Admin-Role-Activated.png)

**Temporary Administrator Role Expiry**

![Temporary Admin Role Expired](../screenshots-sanitised/04-Temporary-Admin-Role-Expired.png)

### 8.2 Access Removal and Lifecycle

**Former Employee Account Disabled**

![Former Employee Account Disabled](../screenshots-sanitised/01-Former-Employee-Account-Disabled.png)

**Temporary OneDrive Access Removed**

![Temporary OneDrive Access Removed](../screenshots-sanitised/05-OneDrive-Temporary-Access-Removed.png)

**Sarah's Eligible Administrator Assignment Removed**

![Sarah Eligible Admin Assignment Removed](../screenshots-sanitised/05-Sarah-Eligible-Admin-Assignment-Removed.png)

### 8.3 Audit and Monitoring

**Entra Audit Logs**

![Entra Audit Logs](../screenshots-sanitised/05-Entra-Audit-Logs.png)

### 8.4 Privileged Access Configuration

**PIM SharePoint Role Settings**

![PIM SharePoint Role Settings](../screenshots-sanitised/10-PIM-SharePoint-Role-Settings.png)

**PIM Role Activation Settings**

![PIM Role Activation Settings](../screenshots-sanitised/12-PIM-SharePoint-Role-Activation-Settings.png)

### 8.5 Privileged Access Testing

**Access Denied Before Activation**

![Admin Centre Access Denied Before Activation](../screenshots-sanitised/16-Sarah-Admin-Centre-Access-Denied-Before-Activation.png)

**Eligible Role Before Activation**

![Eligible Role Before Activation](../screenshots-sanitised/16-Sarah-Eligible-Role-Before-Activation.png)

**Administrator Role Activation Success**

![SharePoint Admin Activation Success](../screenshots-sanitised/17-Sarah-SharePoint-Admin-Activation-Success.png)

### 8.6 SharePoint Access Governance

**Project Phoenix SharePoint Permissions**

![Project Phoenix SharePoint Permissions](../screenshots-sanitised/20-ProjectPhoenix-SharePoint-Permissions.png)

**Microsoft 365 Group Members**

![Project Phoenix Group Members](../screenshots-sanitised/21-ProjectPhoenix-Microsoft365-Group-Members.png)

**Project Phoenix Owners**

![Project Phoenix Owners](../screenshots-sanitised/22-ProjectPhoenix-Owners-MOD-Administrator.png)

**Project Phoenix Members**

![Project Phoenix Members](../screenshots-sanitised/23-ProjectPhoenix-Members-Sarah-Fernando.png)

**SharePoint Edit Access Test**

![Sarah Project Phoenix Edit Access Test](../screenshots-sanitised/24-Sarah-ProjectPhoenix-Edit-Access-Test.png)

### 8.7 Privileged Access Review and Removal

**Active SharePoint Administrator Role**

![Sarah SharePoint Administrator Active](../screenshots-sanitised/25-Sarah-PIM-SharePoint-Administrator-Active.png)

**No Global Administrator Assignment**

![Sarah No Global Administrator Assignment](../screenshots-sanitised/26-Sarah-No-Global-Administrator-Assignment.png)

**SharePoint Administrator Deactivation**

![Sarah SharePoint Administrator Deactivation](../screenshots-sanitised/27-Sarah-SharePoint-Administrator-Deactivation-Success.png)

