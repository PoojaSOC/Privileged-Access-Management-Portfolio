
# Validation Record – Controlled Privileged Access and SharePoint Administration

**Organisation:** Contoso Professional Services  
**Platform:** Microsoft Entra ID and Microsoft 365  
**Scenario:** Controlled Privileged Access and SharePoint Administration  
**Test identity:** Sarah Fernando  
**Environment:** Authorised Microsoft 365 lab

## 1. Purpose of Validation

This document records the validation of the identity and access controls implemented in Scenario 2.

The purpose is to compare the expected access outcomes with the actual results observed during testing. Supporting screenshots and audit evidence are used to demonstrate the results.

## 2. Validation Scope

The validation covers:

- MFA registration and authentication readiness.
- PIM eligible role assignment and activation.
- Privileged role deactivation.
- Conditional Access policy evaluation.
- Project Phoenix SharePoint permissions.
- Confidential document library permissions.
- Former employee OneDrive support and temporary access removal.

## 3. Expected vs Actual Results

### Test 1 – MFA Registration

| Expected Result | Actual Result | Status |
|---|---|---|
| Sarah has suitable authentication methods registered. | Two authentication methods were shown in the user profile. | Verified |
| Privileged role activation requires MFA. | MFA requirement configured in PIM. | Verified |
| Sarah completes MFA during authentication. | Sarah used the Microsoft Authenticator app on her phone and entered the number displayed on the computer to verify her sign-in. The sign-in evidence also showed an MFA claim in the token. | Verified |

### Test 2 – PIM Role Configuration

| Expected Result | Actual Result | Status |
|---|---|---|
| Sarah receives eligible SharePoint Administrator access. | Eligible assignment configured. | Verified |
| Maximum activation is limited to two hours. | Two-hour maximum configured. | Verified |
| MFA is required for activation. | MFA requirement configured. | Verified |
| Justification is required. | Justification requirement configured. | Verified |
| Approval is required where configured. | Approval was not enabled in this lab. | Limitation |
| Sarah does not have permanent active administrator access. | No permanent active assignment configured for Sarah. | Verified |

### Test 3 – Privileged Role Activation and Deactivation

| Expected Result | Actual Result | Status |
|---|---|---|
| Sarah cannot use the eligible role before activation. | Access-denied evidence recorded before activation. | Evidence recorded |
| Sarah can activate the eligible role when required. | Successful PIM activation recorded. | Verified |
| Administrative access is available during activation. | Microsoft 365 and SharePoint admin centre access evidence recorded. | Verified |
| Sarah does not need Global Administrator access. | No Global Administrator assignment shown. | Verified |
| Privileged access is removed after deactivation. | Successful deactivation evidence recorded. | Verified |
| Activation and deactivation can be reviewed. | Microsoft Entra audit evidence captured. | Evidence recorded |

### Test 4 – Conditional Access

| Expected Result | Actual Result | Status |
|---|---|---|
| Administrative sign-ins are evaluated by the policy. | CA-Admin-Strong-Authentication policy reviewed. | Verified |
| Policy is evaluated before enforcement. | Policy remained in Report-only mode. | Verified |
| Emergency access account is excluded. | Exclusion shown in policy evidence. | Verified |
| Policy enforcement is active. | Enforcement was not enabled. | Not enforced |

### Test 5 – Project Phoenix SharePoint Permissions

| Expected Result | Actual Result | Status |
|---|---|---|
| Site permissions are managed through appropriate groups. | Project Phoenix permission groups reviewed. | Evidence recorded |
| Owners and Members access is reviewed. | Owners and Members group membership reviewed. | Evidence recorded |
| Sarah has intended project access. | Sarah's edit access test recorded. | Verified |
| Unauthorised project member access is restricted. | Member access-denied evidence captured. | Evidence recorded |
| Visitor access follows the intended permissions. | Visitor access-denied evidence captured. | Evidence recorded |

### Test 6 – Confidential Document Library Permissions

| Expected Result | Actual Result | Status |
|---|---|---|
| Confidential library has unique permissions. | Unique permissions configured. | Verified |
| Executive test identity has appropriate access. | Executive access evidence captured. | Evidence recorded |
| Sarah's access follows the intended separation. | Sarah's effective permissions showed Full Control. | Finding – Review Required |

**Validation finding:** Sarah's Full Control permission path requires further investigation. The current evidence does not demonstrate that Sarah is excluded from the confidential library.

### Test 7 – Former Employee OneDrive Support

| Expected Result | Actual Result | Status |
|---|---|---|
| Former employee files are protected. | OneDrive files shown as private. | Evidence recorded |
| Approved business documents can be recovered. | Project Phoenix document recovery evidence captured. | Verified |
| Temporary access is removed after the task. | Temporary OneDrive access removal evidence captured. | Verified |
| Access activity is appropriately recorded. | Additional access-removal evidence available. | Evidence recorded |

## 4. Key Findings and Limitations

1. PIM successfully demonstrated eligible SharePoint Administrator access with a two-hour maximum activation.
2. Approval was not enabled in the lab.
3. Conditional Access remained in Report-only mode and was not enforced.
4. Sarah's effective Full Control permission path to the confidential library requires further investigation.
5. Former employee OneDrive access removal was demonstrated through the available evidence.
6. Sarah's login and MFA verification were completed successfully in the lab.

## 5. Overall Validation Conclusion

The implementation demonstrated several important identity-security controls, including eligible privileged access, temporary role activation and deactivation, and group-based SharePoint permission management.

However, not all security outcomes can be considered fully validated. The disabled approval setting, Report-only Conditional Access policy and Sarah's Full Control access to the confidential library must remain documented as limitations or findings.

Further checks are needed to confirm that all users have the correct access permissions and that the required security controls are working as expected.

### Key Findings

- **Privileged Access Management:** Eligible privileged access and temporary role activation and deactivation were demonstrated.
- **MFA Verification:** Sarah completed sign-in verification using Microsoft Authenticator number matching.
- **Approval Workflow:** Approval was not enabled in the lab.
- **Conditional Access:** The policy remained in Report-only mode and was not enforcing access restrictions.
- **SharePoint Permissions:** Sarah had Full Control access to the confidential library. Further review is required to confirm whether this access is appropriate.
- **Access Validation:** Additional checks are required to confirm that permissions follow the principle of least privilege.

### Final Outcome

The project demonstrated practical identity and access management controls in a Microsoft 365 lab environment. It also identified configuration limitations and permission findings that require further review before all security requirements can be considered satisfied.


