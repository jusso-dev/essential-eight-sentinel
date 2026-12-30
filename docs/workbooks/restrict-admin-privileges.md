# Workbook and rules: Restrict administrative privileges

Monitors privileged account separation, standing Global Administrator assignments, Microsoft Entra Privileged Identity Management (PIM) activation justifications, dormant privileged accounts and endpoint credential protection against the [ASD Essential Eight Maturity Model (November 2023)](https://www.cyber.gov.au/resources-business-and-government/essential-cyber-security/essential-eight/essential-eight-maturity-model).

## Artefacts

- **Workbook:** [EssentialEight-RestrictAdminPrivileges.json](../../Solution/Workbooks/EssentialEight-RestrictAdminPrivileges.json)
- **Analytics rules:**
  - [E8-Admin-PrivilegedAccountEmailOrWebAccess.yaml](../../Solution/Analytic%20Rules/E8-Admin-PrivilegedAccountEmailOrWebAccess.yaml)
  - [E8-Admin-StandingGlobalAdminAssigned.yaml](../../Solution/Analytic%20Rules/E8-Admin-StandingGlobalAdminAssigned.yaml)
  - [E8-Admin-PIMActivationWithoutJustification.yaml](../../Solution/Analytic%20Rules/E8-Admin-PIMActivationWithoutJustification.yaml)
  - [E8-Admin-DormantPrivilegedAccountActivity.yaml](../../Solution/Analytic%20Rules/E8-Admin-DormantPrivilegedAccountActivity.yaml)
  - [E8-Admin-DormantPrivilegedAccountReactivatedNoUEBA.yaml](../../Solution/Analytic%20Rules/E8-Admin-DormantPrivilegedAccountReactivatedNoUEBA.yaml) (no UEBA required)

Note: Phishing-resistant MFA enforcement for privileged accounts is also monitored by [E8-MFA-PrivilegedNonPhishingResistantSignIn.yaml](../../Solution/Analytic%20Rules/E8-MFA-PrivilegedNonPhishingResistantSignIn.yaml) and surfaced in this workbook's KPI summary.

## Mapping to Essential Eight requirements

| Requirement ID | Maturity Level | Artefact | Microsoft Sentinel tables |
| :--- | :--- | :--- | :--- |
| `E8-RAP-ML1-02` | ML1 | `E8-Admin-PrivilegedAccountEmailOrWebAccess.yaml`, workbook email/web panel | `SigninLogs`, `IdentityInfo` |
| `E8-RAP-ML2-01` | ML2 | `E8-Admin-DormantPrivilegedAccountActivity.yaml`, `E8-Admin-DormantPrivilegedAccountReactivatedNoUEBA.yaml`, workbook dormant panel | `SigninLogs`, `AADNonInteractiveUserSignInLogs`, `IdentityInfo`, `AuditLogs` |
| `E8-RAP-ML2-02` | ML2 | `E8-Admin-StandingGlobalAdminAssigned.yaml`, workbook PIM panel | `AuditLogs`, `IdentityInfo` |
| `E8-RAP-ML2-03` | ML2 | Workbook Credential Guard and LAPS posture panel | `DeviceTvmSecureConfigurationAssessment` |
| `E8-RAP-ML3-01` | ML3 | `E8-Admin-PIMActivationWithoutJustification.yaml`, workbook PIM panel | `AuditLogs` |
| `E8-RAP-ML3-02` | ML3 | Workbook phishing-resistant MFA KPI and HVCI panel | `SigninLogs`, `IdentityInfo`, `DeviceTvmSecureConfigurationAssessment` |

## Without User and Entity Behavior Analytics

`E8-Admin-DormantPrivilegedAccountActivity.yaml` and `E8-Admin-PrivilegedAccountEmailOrWebAccess.yaml` read role assignments from the `IdentityInfo` table, which is filled only when [User and Entity Behavior Analytics (UEBA)](https://learn.microsoft.com/en-us/azure/sentinel/enable-entity-behavior-analytics) is turned on. Workspaces without UEBA can use `E8-Admin-DormantPrivilegedAccountReactivatedNoUEBA.yaml` instead. It needs only Microsoft Entra ID logs (`SigninLogs`, `AADNonInteractiveUserSignInLogs` and `AuditLogs`), and alerts when a privileged account signs in again after about 14 days with no successful sign-in (matched by object ID and user principal name). Privileged accounts are those with a completed directory role assignment, eligibility or activation in the last 14 days (pending requests do not count), plus any listed in an optional watchlist with the alias `E8PrivilegedAccounts` (SearchKey is the user principal name). [Scheduled analytics rules](https://learn.microsoft.com/en-us/azure/sentinel/detect-threats-custom) look back at most 14 days, so add standing role holders to the watchlist, and run an interactive Logs query over 45 days of sign-ins for the full E8-RAP-ML2-01 review.

## Official references

- [ASD Essential Eight Maturity Model](https://www.cyber.gov.au/resources-business-and-government/essential-cyber-security/essential-eight/essential-eight-maturity-model)
- [Microsoft Entra Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
- [Securing privileged access](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-devices)

## Disclaimer

This is an independent community project. It is not produced, endorsed or supported by ASD, ACSC or Microsoft.
