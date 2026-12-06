# Legacy Sandbox Migration Checklist

## Purpose

Use this checklist to plan and execute a controlled move from a legacy developer sandbox. Adapt each item to your resources, permissions, approved destination, and Microsoft's current guidance.

## Prerequisites

- [ ] Confirm the legacy label, actual expiry date, and available recovery period on the dashboard and in Microsoft's current guidance.
- [ ] Confirm replacement eligibility or identify an approved alternative tenant.
- [ ] Identify resource owners, migration permissions, destination licensing, costs, and a responsible person for validation.
- [ ] Plan completion before expiry; do not rely on being able to restore a deleted tenant.

## Inventory and backup

- [ ] Inventory users, groups, roles, licenses, policies, tenant settings, domains, and dependencies.
- [ ] Inventory source code, scripts, pipelines, configuration, and references to the old tenant, domain, user accounts, and application IDs.
- [ ] Identify test data, mail, calendar, OneDrive, and Teams content that must be retained, subject to policy.
- [ ] Select and test a supported backup or export method for each resource; document items that must be recreated.
- [ ] Store backups securely with appropriate access and retention controls; never commit secrets, credentials, or confidential exports.

## Resource-specific planning

- [ ] **Application registrations:** record redirect URIs, API permissions, consent, and credential dependencies; plan to recreate registrations and issue new credentials securely in the destination.
- [ ] **SharePoint:** inventory sites, lists, files, permissions, and dependencies; verify supported content migration methods and destination access.
- [ ] **Power Platform solutions:** inventory solutions, apps, flows, Dataverse customizations, data, connection references, and environment variables. Verify which components can be exported and imported; plan separate data and connection handling.
- [ ] **Copilot Studio agents:** inventory agent types, instructions, knowledge sources, actions, channels, authentication, and dependencies. Verify the supported move or recreation method for each agent and destination entitlement.
- [ ] **Environment configuration:** document environment type, region, Dataverse, security roles, security groups, policies, connectors, and billing. Recreate only approved settings in the destination.
- [ ] Identify external integrations and update their allowed tenant, application, endpoint, and authentication settings as needed.

## Move and verify

- [ ] Provision the approved destination and verify identity, access, and billing before moving resources.
- [ ] Export supported unmanaged solutions or other resources using current product guidance; managed and default solutions cannot be exported as unmanaged source backups.
- [ ] Redeploy, import, migrate, or recreate each resource using its supported method; resolve dependencies and recreate connections and credentials where required.
- [ ] Complete [post-migration validation](post-migration-validation.md) and obtain owner approval before the legacy sandbox expires.
- [ ] Document remaining gaps and arrange secure retention or disposal of temporary backups in accordance with policy.

> [!IMPORTANT]
> This section requires validation against the latest official Microsoft documentation.
>
> Agent and resource migration support, export limitations, data handling, and cross-tenant requirements differ by component. Do not assume a direct import is available.

## Microsoft references

- [Legacy subscription retirement FAQ](https://learn.microsoft.com/en-us/office/developer-program/legacy-subscription-retirement-faq)
- [Export solutions](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/export-solutions)
