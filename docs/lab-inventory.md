# Lab inventory

Placeholders only. Real values stay in a local `.env` file that is listed in `.gitignore`. Never commit tenant IDs, subscription IDs, emails or secrets.

## Components

| Component | Placeholder | Status | Notes |
|---|---|---|---|
| Entra ID tenant | `<TENANT_ID>` | To confirm | Administered by the owner. Not a school or employer tenant. |
| Initial domain | `<TENANT_PREFIX>.onmicrosoft.com` | To confirm | Lab users live here. |
| Admin account 1 | `<ADMIN_1_UPN>` | To confirm | Daily admin. |
| Admin account 2 | `<ADMIN_2_UPN>` | To confirm | Emergency account. Used rarely. |
| Azure subscription | `<SUBSCRIPTION_ID>` | Planned | Budget alert: `<BUDGET_AMOUNT>` |
| Resource group | `<RESOURCE_GROUP>` | Planned | Region: `<REGION>` |
| Log Analytics workspace | `<WORKSPACE_NAME>` | Planned | Microsoft Sentinel enabled, daily cap set. |
| Microsoft 365 Business Premium trial | `<TRIAL_START_DATE>` | Planned | 30 days. Decide on day 25. |
| Okta developer tenant | `<OKTA_DOMAIN>` | Planned (M1) | SSO and SCIM provisioning. |
| Windows 11 test endpoint | `<ENDPOINT_NAME>` | Planned (M1) | Intune enrollment, endpoint logs. |
| GitHub repositories | n/a | In progress | One repository per module. |

## Data connectors (M0)

| Connector | Status | Validation |
|---|---|---|
| Microsoft Entra ID | Planned | Rows in `SigninLogs` and `AuditLogs` |
| Microsoft 365 | Planned | Rows in `OfficeActivity` |
