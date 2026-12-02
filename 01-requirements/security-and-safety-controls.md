# Security and Safety Controls

## 1. Purpose

This document describes the security and safety controls considered during Scenario 2 – Privileged Access Management.

The aim was to understand how privileged access, authentication, user permissions and security monitoring help protect an organisation's Microsoft 365 environment.

## 2. Identity and Access Security

The following controls were considered during the practical exercise:

- **Least Privilege:** Users should only receive the permissions required for their responsibilities.
- **Privileged Identity Management (PIM):** Administrator roles should be assigned as eligible where possible instead of providing permanent active access.
- **Temporary Access:** Privileged roles should only be activated when administrative work is required.
- **Multi-Factor Authentication (MFA):** Microsoft Authenticator number matching was used to provide additional sign-in verification.
- **Access Removal:** Temporary permissions and administrator access should be removed when they are no longer required.

## 3. SharePoint Access Controls

SharePoint permissions were reviewed as part of the Project Phoenix scenario.

The following security practices were considered:

- Use Owners, Members and Visitors groups to manage site access.
- Assign permissions according to users' responsibilities.
- Review confidential library permissions carefully.
- Avoid giving users Full Control unless it is genuinely required.
- Check effective access rather than relying only on group membership.

During testing, Sarah Fernando was found to have Full Control access to the confidential library. This was recorded as a finding requiring further review.

## 4. Conditional Access and Authentication

An administrator Conditional Access policy was configured in Report-only mode.

This allowed the policy's sign-in results to be reviewed without enforcing the access restrictions.

The policy was not treated as an enforced security control during this exercise.

MFA was also tested using Microsoft Authenticator number matching.

## 5. Monitoring and Audit

Audit records were reviewed to understand how identity and privileged access activities can be monitored.

In a production environment, audit records should be reviewed regularly to help identify:

- Administrator role assignments and removals.
- Privileged role activation and deactivation.
- Changes to user and group permissions.
- Unusual or unauthorised access activities.

## 6. Lab Safety and Data Protection

The following precautions were considered while completing the practical work:

- All activities were performed in a training environment.
- Fictional lab identities were used for the scenario.
- Screenshots were reviewed before being added to GitHub.
- Passwords, authentication codes, tenant identifiers and other sensitive environment details should not be published.
- No changes were made to a live production environment.

## 7. Known Limitations

The following limitations were identified during the exercise:

- PIM approval was not enabled in the lab.
- Conditional Access remained in Report-only mode.
- Sarah's Full Control permission on the confidential library requires further review.

These limitations should be considered before applying similar configurations in a production environment.

## 8. Summary

This exercise helped me understand why security controls need to work together. MFA helps protect sign-ins, PIM limits permanent administrator access, and SharePoint permissions help control access to organisational information.

I also learned the importance of reviewing permissions and documenting limitations rather than assuming that every configuration provides complete protection.
