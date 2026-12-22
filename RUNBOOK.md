# M0 Runbook: Tenant, Sentinel workspace and data connectors

Module: M0 (hub repo `acs-health-lab`)
Status: draft, to be tested step by step and corrected as we go.
All values below are placeholders. Real values live in a local `.env` file that is listed in `.gitignore`. Never commit tenant IDs, subscription IDs, secrets, passwords, real email addresses or phone numbers.

## 1. Purpose

Build the foundation the other modules use: one Microsoft 365 / Entra tenant that you administer, one Azure subscription, one Log Analytics workspace with Microsoft Sentinel enabled, and the Entra ID and Microsoft 365 data connectors turned on, so identity and email logs land in Sentinel.

Result: sign-in and audit events from your own tenant show up in the workspace and can be queried with KQL.

## 2. Prerequisites

- A tenant where you are Global Administrator. The Entra ID connector needs Global Administrator or Security Administrator on the tenant you stream from. The Microsoft 365 connector needs the Microsoft 365 deployment on the same tenant as the Sentinel workspace.
- Do not use a university, employer or client tenant. If the only existing workspace is in a tenant you do not administer, you cannot enable these connectors on it. Create your own.
- Two admin sign-ins on the tenant, each with Microsoft Authenticator on your current phone, plus saved recovery codes in a password manager.
- An email address you control for tenant contact and recovery (not tied to a school or a host you may change).
- For the Azure free account: a phone number, a non-prepaid credit or debit card (a temporary verification hold of about one dollar may appear), and a Microsoft account or GitHub account.
- Permissions: Owner or Contributor on the subscription, and Microsoft Sentinel Contributor on the workspace.
- A password manager. Passwords and recovery codes go there and nowhere else.

## 3. Setup steps

### 3.1 Secure the admin sign-ins first
1. Turn on two-step verification on every admin account and add Microsoft Authenticator on your current phone.
2. Generate the recovery code and store it in the password manager.
3. Keep at least two ways to verify. Add a second email that is not a school address.
4. Sign in once from a private browser window to confirm each admin account works end to end.

### 3.2 Confirm the tenant
1. Open the Entra admin center and confirm the tenant name, that your account holds Global Administrator, and that the primary domain shows as verified.
2. Check Users, Roles and admins, and Entra Connect. Record what exists. A dormant directory-sync setup with "Sync has never run" is harmless.
3. Create lab users on the tenant's `<TENANT_PREFIX>.onmicrosoft.com` domain, not on your real business domain. Do not change the real domain's mail (MX) records.

### 3.3 Azure subscription
1. Sign up for the Azure free account while signed in with the admin account of the tenant from 3.2. Before entering any card, confirm the sign-up page shows your tenant, not another directory.
2. The free account gives a $200 credit to use within 30 days. When the credit ends or 30 days pass, services are disabled unless you move to pay-as-you-go.
3. Create a budget and an alert in Cost Management right away (`<BUDGET_AMOUNT>` per month).

### 3.4 Workspace and Sentinel
1. Create a resource group `<RESOURCE_GROUP>` in `<REGION>`.
2. Create a Log Analytics workspace `<WORKSPACE_NAME>` in that group.
3. Add Microsoft Sentinel to the workspace.
4. Where you manage Sentinel: today the Azure portal works. Microsoft has moved the end of Sentinel management in the Azure portal to March 31, 2027, after which it is Defender portal only. Learn the Defender portal path as well, and note both in your screenshots.

### 3.5 Microsoft 365 Business Premium trial
1. Start the trial only when you are ready to use it, because it runs 30 days from the start. Set a calendar reminder for day 25 to decide.
2. In the Microsoft 365 admin center: Billing, then Purchase services, then Microsoft 365 Business Premium, then free trial.
3. Assign licenses to the lab users only.

### 3.6 Data connectors
1. In Sentinel, open Content hub and install the Microsoft Entra ID solution and the Microsoft 365 solution.
2. Open Data connectors, then Microsoft Entra ID, then Open connector page. Select the log types (sign-in, audit) and Connect.
3. Repeat for the Microsoft 365 connector.
4. Sign-in logs need Entra ID P1 or P2. Check the license in the admin center.

## 4. Validation

1. Sign in as a lab user and fail one sign-in on purpose.
2. After a few minutes, run in Logs:
   - `SigninLogs | take 10`
   - `AuditLogs | take 10`
3. Confirm the connector page shows Connected, and the tables contain rows.
4. Capture screenshots with tenant names, IDs and emails blurred.

## 5. Troubleshooting

- Sign-in jumps to the wrong organization (a school page, or a personal account): use a private window, pick "Work or school account", or sign out of the other sessions.
- "Selected user account does not exist in tenant": the page tried the personal-account directory. Open the portal directly and sign in as the work account.
- Locked out of an admin account because the phone changed: a second Global Administrator can reset the password and require MFA re-registration. Keep two admin accounts and a recovery code so this never needs Microsoft support.
- Connector buttons greyed out or save fails: check your role on the tenant and the workspace.
- No rows after 30 minutes: check that the log types were ticked and that the connector is not in an error state, then generate more sign-in activity.

## 6. Teardown and cost

- Free account: $200 credit, 30 days. After that, services stop unless you upgrade. Use a budget alert if you upgrade.
- Pause: delete the resource group `<RESOURCE_GROUP>` to stop all charges for the workspace.
- Microsoft 365 trial: 30 days. Cancel or convert before it ends. Back up anything needed first.
- Keep the tenant itself, the two admin accounts and the recovery codes.
