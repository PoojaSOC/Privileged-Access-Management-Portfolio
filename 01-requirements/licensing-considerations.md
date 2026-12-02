# Licensing Considerations

## 1. Purpose

This document records the licensing considerations for Scenario 2 – Privileged Access Management.

The practical exercise used Microsoft Entra ID, Privileged Identity Management (PIM), Microsoft 365 and SharePoint to explore identity security and access management.

## 2. Features Used in the Lab

The following features were used during the practical exercise:

| Feature | Purpose |
|---|---|
| Microsoft Entra ID | Manage users, identities and access |
| Privileged Identity Management (PIM) | Manage eligible administrator roles and temporary activation |
| Multi-Factor Authentication (MFA) | Add an extra layer of sign-in protection |
| Conditional Access | Review sign-in security requirements |
| SharePoint Online | Manage site access, groups and library permissions |
| Audit Logs | Review identity and access-related activities |

## 3. Licensing Considerations

- PIM functionality depends on the appropriate Microsoft Entra licensing.
- Conditional Access features also have licensing requirements.
- Microsoft 365 and SharePoint licensing determines which services and features users can access.
- The licences available in a training tenant may differ from those in a production environment.
- Organisations should confirm their licensing requirements before implementing these controls.

## 4. Lab Observations

During this exercise, I was able to work with PIM, activate the eligible SharePoint Administrator role, configure MFA and test SharePoint permissions.

However, the exact licence subscription and SKU assigned to the training tenant were not confirmed as part of this exercise.

PIM approval was not enabled in the lab, and the administrator Conditional Access policy remained in Report-only mode.

These limitations have been documented in the validation and lessons-learned sections.

## 5. Production Considerations

Before implementing a similar solution in a real organisation, I would recommend:

1. Confirming the Microsoft Entra licensing required for PIM.
2. Checking Conditional Access licensing requirements.
3. Reviewing Microsoft 365 and SharePoint licence availability.
4. Confirming that all required features are included in the organisation's subscription.
5. Reviewing licence allocation and usage regularly.

## 6. Summary

This exercise helped me understand that licensing is an important part of planning identity and access management solutions.

Before implementing security controls in a production environment, organisations need to confirm that the required licences are available and that the selected features are supported by their subscription.
