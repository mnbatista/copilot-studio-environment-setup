# Legacy Microsoft 365 Developer Sandbox Retirement

Learn what happens when a legacy Microsoft 365 Developer Sandbox expires and how to prepare for migration.

**Estimated reading time:** 3 minutes

> [!IMPORTANT]
> Microsoft is retiring legacy developer sandboxes.
>
> If your subscription is labeled **Legacy sandbox**,
> you must preserve any resources you want to keep
> before the subscription is permanently deleted.

---

## 1. Is Your Sandbox Affected?

1. Open the [Microsoft 365 Developer Dashboard](https://developer.microsoft.com/microsoft-365/profile).
2. Sign in with your Developer Program account.
3. Check whether your subscription displays **Legacy sandbox**.
4. Review its status and expiration date.

> [!NOTE]
> Your Developer Program membership is not being retired.
> The change affects legacy sandbox subscriptions.

---

## 2. What Happens When It Expires?

Microsoft describes the following retirement process:

| Stage | What happens |
|---|---|
| Final renewal | Eligible subscriptions receive one final 60-day renewal |
| Expiration | The legacy subscription expires |
| Recovery period | 30 days of read-only access for administrator recovery |
| Permanent deletion | Subscription and data are deleted after the recovery period |

> [!WARNING]
> The recovery period is not intended for continued development.
>
> Complete your backups and migration before expiration.
> Check your own dashboard for the applicable dates.

After permanent deletion, the legacy subscription
and its data cannot be restored.

**Reference:** [Legacy Subscription Retirement FAQ](https://learn.microsoft.com/en-us/office/developer-program/legacy-subscription-retirement-faq)

---

## 3. Can You Migrate to a New Sandbox?

**Yes, but not through direct**enant conversion.**

If you're eligible, you can provision a replacement
Microsoft 365 E5 Developer Sandbox.

The replacement uses:

- A new Microsoft Entra tenant
- A new tenant ID
- A new tenant domain
- New service configurations

Your existing resources are not transferred automatically.

You must export, migrate, redeploy, or recreate
resources using supported methods.

**Next:** [Microsoft 365 Developer Sandbox Setup](../docs/04-m365-developer-sandbox.md)

---

## 4. Can You Use an Existing Microsoft 365 Tenant?

**Yes.**

You don't necessarily need another Developer Sandbox.

You can migrate supported resources to an existing
Microsoft 365 tenant, provided it has:

- Appropriate licensing
- Sufficient storage and capacity
- Required services
- Administrative permissions
- Compatible configurations

> [!IMPORTANT]
> A paid Microsoft 365 subscription does not
> automatically provide every service or capability
> available in an E5 Developer Sandbox.
>
> Validate your destination before migration.

---

## 5. What Should You Preserve?

Start by identifying resources that exist only
in your legacy environment.

| Service | Examples |
|---|---|
| SharePoint Online | Sites, lists, libraries, pages, documents |
| Microsoft Teams | Teams, channels, files, configurations |
| Power Platform | Apps, flows, solutions, Dataverse resources |
| Microsoft Entra ID | App registrations, groups, permissions |
| Copilot Studio | Agents, knowledge sources, connections |
| Microsoft Graph | Application permissions and integrations |
| SPFx | Packages, source code, deployment settings |
| Exchange Online | Test mailboxes and calendar data |

> [!CAUTION]
> Not every resource supports direct export and import.
>
> Connections, identities, secrets, permissions,
> and tenant-specific settings may need to be recreated.
>
> Exporting a Power Platform solution is not
> equivalent to backing up an entire tenant.

For supported Power Platform components, see
[Export Solutions](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/export-solutions).

---

## 6. Recommended Migration Approach

Follow these steps:

1. **Inventory:** Identify resources and dependencies.
2. **Prioritize:** Select what must be preserved.
3. **Backup:** Export supported content and configurations.
4. **Prepare:** Validate the destination tenant.
5. **Migrate:** Move or recreate resources using supported methods.
6. **Validate:** Test the migrated resources.
7. **Retire:** Stop using the legacy environment after validation.

> [!TIP]
> Start with a small SharePoint site or development
> solution before migrating more complex resources.

---

## 7. Next Steps

**Ready to plan your migration?**

[Open the Migration Checklist](migration-checklist.md)

**Already completed your migration?**

[Run Post-Migration Validation](post-migration-validation.md)

**Need to prepare a new sandbox?**

[Microsoft 365 Developer Sandbox Setup](../docs/04-m365-developer-sandbox.md)

---

## Official Microsoft Resources

- [Legacy Sandbox Retirement FAQ](https://learn.microsoft.com/en-us/office/developer-program/legacy-subscription-retirement-faq)
- [Microsoft 365 Developer Program](https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program)
- [Export Power Platform Solutions](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/export-solutions)

---

**Home:** [README](../README.md) |
**Next:** [Migration Checklist](migration-checklist.md)