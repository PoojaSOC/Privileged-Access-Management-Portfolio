# Implementation Record – Controlled Privileged Access and SharePoint Administration

**Organisation:** Contoso Professional Services  
**Platform:** Microsoft Entra ID and Microsoft 365  
**Scenario:** Controlled Privileged Access and SharePoint Administration  
**Test identity:** Sarah Fernando  
**Job title:** Senior IT Support Engineer  
**Environment:** Authorised Microsoft 365 lab

## Project Overview

The purpose of this project was to configure and test controlled administrative access for SharePoint Online.

The work included checking Sarah's authentication readiness, configuring eligible privileged access through Microsoft Entra Privileged Identity Management (PIM), reviewing Conditional Access, configuring Project Phoenix permissions and testing access to restricted business documents.

All activities were completed in an authorised Microsoft 365 lab environment using fictional test identities.

## Documentation Structure

This implementation record describes the configuration work and supporting evidence.

- **02-identity-design/** – The identity and group design is documented separately in `identity-design.md`.
- **03-implementation/** – This document records the implementation activities, configurations and supporting screenshots.
- **04-validation/** – Detailed expected-versus-actual test results, access outcomes and identified limitations are documented separately.

---

# Implementation Summary

## Phase 1 – MFA Registration and Verification

### Business Requirement

Sarah needed suitable authentication methods registered before using privileged role activation. The PIM role activation policy was also configured to require MFA.

### Platform and Navigation

**Platform:** Microsoft Entra Admin Center

**Navigation:** Identity → Users → Sarah Fernando → Authentication methods

### Implementation Activities

1. Open Sarah Fernando's user account.
2. Review the authentication methods registered for the account.
3. Check the account's authentication readiness.
4. Review the available sign-in evidence for Sarah.
5. Configure the SharePoint Administrator PIM activation policy to require MFA.

### Configuration and Verification

Sarah's user profile showed two authentication methods available. The sign-in evidence showed the authentication requirement as single-factor, with the additional detail that the MFA requirement was satisfied by a claim in the token.

This indicates that the sign-in relied on an existing MFA claim; it does not prove that a new MFA prompt occurred during that particular sign-in.

### Security Considerations

- Confirm suitable authentication methods are registered before privileged access is needed.
- Require MFA as part of privileged role activation.
- Review sign-in details carefully and distinguish a fresh MFA challenge from an MFA claim in a token.
- Do not publish authentication secrets, recovery codes or personal authentication details.

## Implementation Evidence

### Evidence 1 – Sarah's Authentication Methods Overview

![MFA Overview](../screenshots-sanitised/03-MFA-Overview.png)

### Evidence 2 – Authenticator Setup

![Authenticator Setup](../screenshots-sanitised/04-Sarah-Authenticator-Setup.png)

### Evidence 3 – Initial Authentication-Method Status Before Registration

![Authentication Methods Not Registered](../screenshots-sanitised/02-Sarah-Authentication-Methods-Not-Registered.png)

### Evidence 4 – Additional MFA Overview Evidence

![MFA Sign-in Evidence](../screenshots-sanitised/06-Sarah-Fernando-SignIn-MFA-Evidence.png)


## Phase 2 – PIM SharePoint Administrator Configuration

### Business Requirement

Sarah occasionally needs SharePoint administrative permissions to complete support tasks. The role should not remain permanently active. PIM was used to make the role eligible for time-limited activation.

### Platform and Navigation

**Platform:** Microsoft Entra Admin Center  
**Navigation:** Identity Governance → Privileged Identity Management → Microsoft Entra roles → SharePoint Administrator → Settings

### Implementation Steps

1. Open Privileged Identity Management.
2. Select Microsoft Entra roles.
3. Locate SharePoint Administrator.
4. Review the role settings.
5. Set the maximum activation duration to two hours.
6. Require Azure MFA and a justification for activation.
7. Review notification settings.
8. Save the role settings.
9. Assign Sarah as eligible rather than permanently active.

### Configuration Applied

| Setting | Configuration |
|---|---|
| Privileged role | SharePoint Administrator |
| Assignment type | Eligible |
| Maximum activation duration | 2 hours |
| MFA on activation | Required |
| Justification on activation | Required |
| Approval | Not enabled in this lab |
| Permanent active assignment | Not configured for Sarah |

Approval was not enabled because a separate approver was not configured in the lab. The role was configured for eligible, time-limited activation rather than permanent active access.

### Security Considerations

- Use eligible access instead of permanent active permissions.
- Require MFA and a business justification for activation.
- Limit activation to the shortest practical period.
- Keep notification and audit settings available for monitoring.
- Do not describe approval as enforced when it was not configured.
- Manage privileged access through the designated security group.

## Implementation Evidence

### Evidence 1 – SharePoint Administrator Role Settings

![SharePoint Administrator Role Settings](../screenshots-sanitised/10-PIM-SharePoint-Role-Settings.png)

### Evidence 2 – Sarah's Eligible SharePoint Administrator Assignment

![Sarah Eligible SharePoint Administrator](../screenshots-sanitised/11-Sarah-Eligible-SharePoint-Admin.png)

### Evidence 3 – Activation Requirements and Duration

![PIM Role Activation Settings](../screenshots-sanitised/12-PIM-SharePoint-Role-Activation-Settings.png)

### Evidence 4 – PIM Notification Settings

![PIM Notification Settings](../screenshots-sanitised/13-PIM-SharePoint-Notification-Settings.png)

### Evidence 5 – Saved PIM Role Settings

![PIM Settings Saved](../screenshots-sanitised/14-PIM-SharePoint-Settings-Saved.png)

### Evidence 6 – No Active Administrator Assignment Before Activation

![Sarah No Active Administrator Assignment](../screenshots-sanitised/15-Sarah-No-Active-Administrator-Assignment.png)

### Evidence 7 – Admin Centre Access Before Activation

![Sarah Admin Centre Access Denied Before Activation](../screenshots-sanitised/16-Sarah-Admin-Centre-Access-Denied-Before-Activation.png)


## Phase 3 – Privileged Role Activation and Deactivation

### Business Requirement

When Sarah needed to perform SharePoint administration, she had to activate the eligible role for a limited period. The administrative permission should be removed when the activation ended.

### Implementation Activities

1. Sign in using Sarah’s test identity.
2. Open PIM and request activation of the eligible SharePoint Administrator role.
3. Provide the required justification.
4. Complete the configured authentication requirement.
5. Confirm that the role became active.
6. Check access to the relevant administration portal during the activation period.
7. Deactivate the role or allow the temporary activation to expire.
8. Review the resulting status and available audit evidence.

### Observed Outcome

The evidence set includes a successful activation, access to the administration centre during activation, and a successful deactivation. A separate screenshot also shows that Sarah did not have a Global Administrator assignment. This supports the principle that SharePoint administration did not require granting the broader Global Administrator role.

### Security Considerations

- Activate privileged access only when a task requires it.
- Record a clear business justification.
- Keep the activation within the configured two-hour limit.
- Confirm that the role is no longer active after the task.
- Use the least-privileged role that meets the task requirement.

## Implementation Evidence

### Evidence 1 – Sarah's Successful PIM Activation

![Sarah PIM Activation Success](../screenshots-sanitised/12-Sarah-PIM-Activation-Success.png)

### Evidence 2 – Microsoft 365 Admin Centre Access During Activation

![Microsoft 365 Admin Centre Access During Activation](../screenshots-sanitised/18-Sarah-M365-Admin-Centre-Access-During-Activation.png)

### Evidence 3 – SharePoint Admin Centre Access

![Sarah SharePoint Admin Centre Access](../screenshots-sanitised/19-Sarah-SharePoint-Admin-Centre-Access.png)

### Evidence 4 – SharePoint Administrator Role Shown as Active

![Sarah SharePoint Administrator Active](../screenshots-sanitised/25-Sarah-PIM-SharePoint-Administrator-Active.png)

### Evidence 5 – No Global Administrator Assignment for Sarah

![Sarah No Global Administrator Assignment](../screenshots-sanitised/26-Sarah-No-Global-Administrator-Assignment.png)

### Evidence 6 – Successful Deactivation

![Sarah SharePoint Administrator Deactivation Success](../screenshots-sanitised/27-Sarah-SharePoint-Administrator-Deactivation-Success.png)

### Evidence 7 – Microsoft Entra Audit Log Evidence

![Microsoft Entra Audit Logs](../screenshots-sanitised/05-Entra-Audit-Logs.png)


## Phase 4 – Conditional Access Policy Configuration

### Business Requirement

Administrative sign-ins should be subject to additional authentication controls. A Conditional Access policy was configured for evaluation in Report-only mode.

### Platform and Navigation

**Platform:** Microsoft Entra Admin Center  
**Navigation:** Protection → Conditional Access → Policies

### Implementation Steps

1. Open Conditional Access policies.
2. Locate the CA-Admin-Strong-Authentication policy.
3. Review the configured assignments and grant controls.
4. Confirm the policy is in Report-only mode.
5. Review the available sign-in evaluation evidence.
6. Check the emergency access account exclusion in the policy configuration.

### Configuration Applied

| Setting | Observed configuration |
|---|---|
| Policy name | CA-Admin-Strong-Authentication |
| Policy mode | Report-only |
| Enforcement | Not enabled |
| Emergency access exclusion | Shown in the policy evidence |

### Security Considerations

- Review Report-only results before enabling enforcement.
- Confirm the intended users, roles and cloud apps are included.
- Protect emergency access accounts from accidental lockout.
- Do not report a Report-only policy as an enforced security control.

## Implementation Evidence

### Evidence 1 – CA-Admin-Strong-Authentication Policy

![CA Admin Strong Authentication Policy](../screenshots-sanitised/CA-Admin-Strong-Authentication.png)

### Evidence 2 – Conditional Access Policy Overview

![Conditional Access Policy Overview](../screenshots-sanitised/04-Conditional-Access-Overview.png)

### Evidence 3 – Report-only Sign-in Evaluation Results

![Admin CA Report Only Sign-in Results](../screenshots-sanitised/03-Admin-CA-Report-Only-SignIn-Results.png)

### Evidence 4 – Emergency Access Account Exclusion

![Emergency Access Account CA Exclusion](../screenshots-sanitised/04-Emergency-Account-CA-Exclusion.png)


## Phase 5 – Project Phoenix SharePoint Permissions

### Business Requirement

Project Phoenix required a SharePoint site with access managed through project groups. The implementation involved reviewing site permissions, group membership and the access available to test identities.

### Platform and Navigation

**Platform:** SharePoint Online  
**Navigation:** Project Phoenix site → Settings → Site permissions

### Implementation Activities

1. Open the Project Phoenix SharePoint site.
2. Review the site's permission groups.
3. Review the Microsoft 365 group membership.
4. Check the Owners and Members group membership.
5. Test Sarah’s project access.
6. Review the available member and visitor access-denied evidence.

### Security Considerations

- Use group membership to manage site access.
- Check effective permissions rather than relying only on group names.
- Keep site collaboration permissions separate from tenant-wide administrative roles.
- Investigate any unexpected access path before claiming that access is restricted.

## Implementation Evidence

### Evidence 1 – Project Phoenix SharePoint Permissions

![Project Phoenix SharePoint Permissions](../screenshots-sanitised/20-ProjectPhoenix-SharePoint-Permissions.png)

### Evidence 2 – Project Phoenix Microsoft 365 Group Membership

![Project Phoenix Microsoft 365 Group Members](../screenshots-sanitised/21-ProjectPhoenix-Microsoft365-Group-Members.png)

### Evidence 3 – Project Phoenix Owners Group Membership

![Project Phoenix Owners Group](../screenshots-sanitised/22-ProjectPhoenix-Owners-MOD-Administrator.png)

### Evidence 4 – Project Phoenix Members Group Membership

![Project Phoenix Members Group](../screenshots-sanitised/23-ProjectPhoenix-Members-Sarah-Fernando.png)

### Evidence 5 – Sarah’s Project Phoenix Edit Access Test

![Sarah Project Phoenix Edit Access](../screenshots-sanitised/24-Sarah-ProjectPhoenix-Edit-Access-Test.png)

### Evidence 6 – Project Member Access-Denied Test

![Project Member Access Denied](../screenshots-sanitised/03-Project-Member-Access-Denied.png)

### Evidence 7 – Project Visitor Access-Denied Test

![Project Visitor Access Denied](../screenshots-sanitised/04-Project-Visitor-Access-Denied.png)


## Phase 6 – Confidential Document Library Permissions

### Business Requirement

The Project Phoenix site included a separate library for confidential executive documents. Access to this library needed to be more restrictive than general project site access.

### Platform and Navigation

**Platform:** SharePoint Online  
**Navigation:** Project Phoenix site → Documents → Executive Confidential Documents → Manage access

### Implementation Activities

1. Open the Executive Confidential Documents library.
2. Review the library's permission settings.
3. Configure unique permissions for the library.
4. Review the identities and groups with access.
5. Check the executive test identity's access.
6. Compare the library's permissions with the general project site permissions.

### Security Considerations

The effective-permissions evidence shows Sarah with Full Control through the permissions path displayed in the lab. This should be reviewed against the intended separation between SharePoint administration and project or confidential-library access. Do not describe Sarah as excluded from the confidential library unless the effective permissions have been changed and retested.

## Implementation Evidence

### Evidence 1 – Unique Permissions on the Confidential Library

![Executive Confidential Library Unique Permissions](../screenshots-sanitised/Exercise8_01_Unique_Permissions.png)

### Evidence 2 – Executive Test Identity Access

![Executive Test Identity Access](../screenshots-sanitised/Exercise8_02_Executive_Access.png)

### Evidence 3 – Sarah’s Effective Permissions Shown for the Confidential Library

![Sarah Confidential Library Full Control](../screenshots-sanitised/14-Sarah-Confidential-Library-Full-Control.png)


## Phase 7 – Former Employee OneDrive Support Exercise

### Business Requirement

The scenario required a controlled process for accessing business documents associated with a former employee. Temporary access should be removed when the support task is complete.

### Implementation Activities

1. Review the former employee's OneDrive location.
2. Check the available business documents and access status.
3. Review the evidence of the document recovery exercise.
4. Check the evidence showing temporary OneDrive access removal.

### Security Considerations

- Access former employee data only for an approved business purpose.
- Use the minimum access required for the recovery task.
- Avoid unnecessary sharing links.
- Remove temporary access when the task is complete.
- Retain appropriate audit evidence of the access and removal process.

## Implementation Evidence

### Evidence 1 – Former Employee OneDrive Files Shown as Private

![Former Employee OneDrive Files Private](../screenshots-sanitised/06-Former-Employee-OneDrive-Files-Private.png)

### Evidence 2 – Project Phoenix Document Recovery Evidence

![Project Phoenix Document Recovered](../screenshots-sanitised/03-Project-Phoenix-Document-Recovered.png)

### Evidence 3 – Temporary OneDrive Access Removed

![Temporary OneDrive Access Removed](../screenshots-sanitised/03-Temporary-OneDrive-Access-Removed.png)

### Evidence 4 – Additional Evidence of Temporary OneDrive Access Removal

![Additional OneDrive Access Removal Evidence](../screenshots-sanitised/05-OneDrive-Temporary-Access-Removed.png)

## Implementation Summary

The lab work covered Sarah’s MFA registration status, PIM role settings, eligible SharePoint Administrator assignment, privileged role activation and deactivation, Conditional Access policy evaluation, Project Phoenix permissions, confidential library permissions and the former employee OneDrive support exercise.

The evidence shows that the PIM role was configured for eligible access with a two-hour maximum activation, MFA and justification requirements. Approval was not enabled. The Conditional Access policy remained in Report-only mode. The confidential library evidence also identified an effective Full Control permission path for Sarah that should be considered during validation.

### Next Stage – 04-validation/

The next document, `04-validation/`, should record each expected access outcome against the actual test result.

Any unresolved permission issue or limitation will be clearly documented .
