# Legacy Sandbox Migration Checklist

A practical checklist for migrating resources from a legacy Microsoft 365 Developer Sandbox to a new or existing Microsoft 365 tenant.

**Estimated reading time:** 3 minutes

> [!IMPORTANT]
> Legacy developer sandboxes cannot be converted directly.
>
> Resources must be migrated, exported, redeployed,
> or recreated using supported methods.
>
> Complete backups before the source subscription expires.

---

## 1. Check Your Legacy Sandbox

- [ ] Open the [Developer Program Dashboard](https://developer.microsoft.com/microsoft-365/profile).
- [ ] Confirm that the subscription is labeled **Legacy sandbox**.
- [ ] Record the expiration and permanent deletion dates.
- [ ] Confirm administrative access to the source tenant.
- [ ] Identify important resources that must be preserved.
- [ ] Review the [official retirement FAQ](https://learn.microsoft.com/en-us/office/developer-program/legacy-subscription-retirement-faq).

> [!WARNING]
> Do not rely on the recovery period to perform
> your migration.
>
> Complete the migration while the source
> environment is still operational.

---

## 2. Prepare Your Destination

Your destination can be a new developer sandbox
or an existing Microsoft 365 tenant.

- [ ] Confirm access to the destination tenant.
- [ ] Verify available Microsoft 365 licenses.
- [ ] Check SharePoint Online availability.
- [ ] Verify storage capacity.
- [ ] Confirm administrative permissions.
- [ ] Review Power Platform and Copilot Studio requirements.
- [ ] Identify any additional licensing or migration costs.
- [ ] Review applicable security and data policies.

> [!TIP]
> A paid Microsoft 365 tenant can be a valid
> migration destination.
>
> However, available services and capabilities
> depend on its subscriptions and configuration.

---

## 3. Inventory Your Resources

Before migrating anything, identify what exists
in the source environment.

### SharePoint Online

- [ ] Inventory SharePoint sites.
- [ ] Identify sites containing important labs or PoCs.
- [ ] Review document libraries and files.
- [ ] Inventory SharePoint lists and metadata.
- [ ] Identify custom pages and web parts.
- [ ] Identify SPFx solutions and dependencies.
- [ ] Review permissions and sharing settings.
- [ ] Identify Power Automate flows connected to SharePoint.

### Power Platform

- [ ] Inventory Power Apps applications.
- [ ] Inventory Power Automate flows.
- [ ] Identify Dataverse solutions and tables.
- [ ] Review environment variables.
- [ ] Identify connection references.
- [ ] Check available export options.
- [ ] Identify components requiring recreation.

### Microsoft Entra ID

- [ ] Inventory application registrations.
- [ ] Record API permissions and consent requirements.
- [ ] Identify redirect URIs.
- [ ] Identify authentication dependencies.
- [ ] Review security groups and role assignments.
- [ ] Plan new credentials and application registrations.

### Other Microsoft 365 Resources

- [ ] Microsoft Teams and associated files.
- [ ] Exchange Online test mailboxes.
- [ ] OneDrive files.
- [ ] Copilot Studio agents.
- [ ] Microsoft Graph integrations.
- [ ] Scripts, repositories, and automation.
- [ ] External services and API integrations.

> [!CAUTION]
> Do not publish credentials, access tokens,
> private tenant information, or confidential
> data in public GitHub repositories.

---

## 4. Back Up Important Resources

- [ ] Export supported SharePoint content.
- [ ] Preserve important documents and files.
- [ ] Export supported Power Platform solutions.
- [ ] Back up source code and scripts.
- [ ] Document application configurations.
- [ ] Record dependencies between services.
- [ ] Store backups securely.
- [ ] Verify that exported files can be accessed.

> [!IMPORTANT]
> A Power Platform solution export is not
> a complete tenant backup.
>
> Data, connections, credentials, and
> tenant-specific settings may require
> separate handling.
>
> Managed solutions and the Default Solution
> cannot be exported directly using the
> standard solution export process.

See [Export Power Platform Solutions](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/export-solutions).

---

## 5. Plan Your Migration

For each resource, define:

| Item | Description |
|---|---|
| Source | Original site, application, or resource |
| Destination | Target location |
| Migration method | Export, import, redeploy, or recreate |
| Dependencies | Required services or components |
| Priority | High, Medium, or Low |
| Validation | How success will be verified |

Recommended migration order:

1. Identity and authentication dependencies.
2. Required environment configurations.
3. SharePoint sites and content.
4. Applications and customizations.
5. Power Platform solutions and connections.
6. Copilot Studio agents and integrations.
7. Final validation.

> [!NOTE]
> This is a suggested order.
> Adjust it according to the dependencies
> of your actual resources.

---

## 6. Run a Pilot Migration

Before migrating everything:

- [ ] Select a small, representative resource.
- [ ] Confirm that the migration method is supported.
- [ ] Prepare the destination.
- [ ] Execute the migration.
- [ ] Validate content and configuration.
- [ ] Test permissions and dependencies.
- [ ] Document any issues.
- [ ] Update the migration approach if necessary.

> [!TIP]
> A small SharePoint site containing test
> documents, lists, and pages can be a
> useful migration pilot.

---

## 7. Execute the Migration

- [ ] Confirm that backups are available.
- [ ] Prepare destination resources.
- [ ] Migrate or recreate resources using supported methods.
- [ ] Reconfigure permissions.
- [ ] Recreate connections and credentials.
- [ ] Update tenant-specific URLs and identifiers.
- [ ] Reconfigure application registrations.
- [ ] Validate external integrations.
- [ ] Document migration results.

---

## 8. Validate the Destination

After migration:

- [ ] Confirm SharePoint sites are accessible.
- [ ] Verify documents, lists, and metadata.
- [ ] Test SharePoint pages and SPFx components.
- [ ] Validate Power Apps and Power Automate flows.
- [ ] Verify application authentication.
- [ ] Test Copilot Studio agents, where applicable.
- [ ] Confirm permissions and access.
- [ ] Review remaining issues.

Use the [Post-Migration Validation Checklist](post-migration-validation.md).

---

## 9. Finalize the Migration

- [ ] Confirm that important resources were preserved.
- [ ] Document resources that could not be migrated.
- [ ] Verify that backups are stored securely.
- [ ] Remove obsolete connections and credentials where appropriate.
- [ ] Update technical documentation.
- [ ] Confirm that the destination is operational.
- [ ] Complete the migration before source deletion.

> [!WARNING]
> Once the legacy subscription is permanently
> deleted, its data cannot be recovered.

---

## Official Microsoft Resources

- [Legacy Sandbox Retirement FAQ](https://learn.microsoft.com/en-us/office/developer-program/legacy-subscription-retirement-faq)
- [Export Power Platform Solutions](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/export-solutions)
- [Microsoft 365 Developer Program](https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program)

---

**Previous:** [Legacy Sandbox Overview](legacy-sandbox-overview.md)  
**Next:** [Post-Migration Validation](post-migration-validation.md)  
**Home:** [README](../README.md)