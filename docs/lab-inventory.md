# Lab inventory

Template. Real tenant names, IDs and addresses are never written here; use placeholders.

| Component | Role | Status | Notes |
|---|---|---|---|
| Entra ID tenant (`<TENANT_ID>`) | Identity provider | To record | Shared by Sentinel and Microsoft 365 |
| Microsoft Sentinel workspace (`<WORKSPACE_NAME>`) | SIEM | To record | Region and retention to record |
| Microsoft 365 Business Premium trial | Users, mailboxes, Intune, Defender | Starts 2026-12-20 | 30-day trial; extend or end before it lapses |
| Okta developer tenant | SSO and SCIM provisioning | Planned (M1) | |
| Windows 11 test endpoint(s) | Intune enrollment, endpoint logs | Planned (M1) | |
| GitHub repositories | Code, runbooks, evidence | In progress | One repository per module |

## Data connectors (M0)

| Connector | Status | Validation query |
|---|---|---|
| Microsoft Entra ID | Planned | To add |
| Microsoft 365 | Planned | To add |
