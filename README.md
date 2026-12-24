# ACS Health Lab

Hub repository for a security portfolio built around a simulated dental clinic, the "ACS Health Zero Trust Clinic". Each module has its own repository with a RUNBOOK.md that lets a reader rebuild it from scratch.

**Everything here is a lab. It uses no real patient data and no real client data.**

## Modules

| Module | Repository | Focus | Status |
|---|---|---|---|
| M0 | acs-health-lab (this repo) | Lab inventory, Microsoft 365 tenant joined to Sentinel, data connectors | In progress |
| M1 | identity-lab | Users, Conditional Access, Intune, SSO, SCIM, joiner/mover/leaver automation | In progress |
| M2 | m365-security | Email protection, data-loss prevention, audit log | Planned |
| M3 | detection-as-code | Detection rules in Git, deployed to Sentinel | Planned |
| M4 | triage-copilot | Local-LLM alert triage assistant | Planned |
| M5 | llm-redteam-note | Prompt-injection testing of the triage tool | Planned |
| M6 | clinic-grc-pack | HIPAA risk assessment and framework profiles | Planned |

## Conventions

- Placeholders such as `<TENANT_ID>` replace real identifiers. Real values stay in local `.env` files that are never committed.
- Every push is scanned for secrets by a GitHub Action (see `.github/workflows`).
- Screenshots are redacted before they are committed.
- A claim appears in a README only after the repository shows the evidence for it.

See `docs/lab-inventory.md` for the components of the lab.
