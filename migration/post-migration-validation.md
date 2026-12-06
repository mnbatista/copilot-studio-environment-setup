# Post-Migration Validation

Verify that your resources work correctly after migrating from a legacy Microsoft 365 Developer Sandbox to a new or existing Microsoft 365 tenant.

**Estimated reading time:** 3 minutes

> [!IMPORTANT]
> A successful migration or import does not guarantee
> that applications, permissions, and integrations
> are working correctly.
>
> Always validate the destination before retiring
> the source environment.

---

## 1. Before You Start

Make sure you have:

- [ ] Completed the [Migration Checklist](migration-checklist.md).
- [ ] Access to the source inventory.
- [ ] Administrative or appropriate testing permissions.
- [ ] Access to the destination tenant.
- [ ] A list of resources requiring validation.

> [!TIP]
> Compare the destination against your original inventory.
> Do not rely only on what appears in the destination.

---

## 2. Validate the Destination Tenant

- [ ] Confirm the correct Microsoft Entra tenant.
- [ ] Verify required user accounts and groups.
- [ ] Check administrative and security roles.
- [ ] Confirm required Microsoft 365 licenses.
- [ ] Verify storage and service availability.
- [ ] Review applicable security and data policies.

### Microsoft Entra ID

- [ ] Verify recreated application registrations.
- [ ] Confirm redirect URIs.
- [ ] Review API permissions and administrator consent.
- [ ] Validate authentication.
- [ ] Confirm that new credentials are stored securely.

> [!CAUTION]
> Never reuse or publish credentials without
> validating the security requirements.
>
> Do not store client secrets or access tokens
> in public repositories.

---

## 3. Validate SharePoint Online

For each migrated SharePoint site:

### Sites and Content

- [ ] Site opens successfully.
- [ ] Site pages load correctly.
- [ ] Document libraries are accessible.
- [ ] Required documents are present.
- [ ] SharePoint lists contain the expected items.
- [ ] Important metadata and columns are preserved.
- [ ] Required content types are available.
- [ ] Representative files can be opened.

### Permissions

- [ ] Site owners have the correct access.
- [ ] Members and visitors have appropriate permissions.
- [ ] Unique permissions were reviewed.
- [ ] Sharing settings match the intended configuration.

### Customizations

- [ ] SPFx solutions are deployed where required.
- [ ] Custom web parts load correctly.
- [ ] Site navigation works.
- [ ] Important links point to the destination.
- [ ] Connected Power Automate flows are operational.

> [!TIP]
> For SharePoint labs and PoCs, test the actual
> functionality of each solution.
>
> A site that opens successfully may still contain
> broken integrations or customizations.

---

## 4. Validate Power Platform

### Power Apps

- [ ] Required applications are available.
- [ ] Applications open successfully.
- [ ] Data sources are connected.
- [ ] Required permissions are configured.
- [ ] Key application functionality works.

### Power Automate

- [ ] Required flows are available.
- [ ] Connections were recreated or updated.
- [ ] Connection references are valid.
- [ ] Triggers work correctly.
- [ ] Test executions complete successfully.

### Dataverse

- [ ] Required tables exist.
- [ ] Expected data is available.
- [ ] Relationships and configurations are valid.
- [ ] Security roles are correctly assigned.
- [ ] Environment variables have the correct values.

> [!NOTE]
> Importing a Power Platform solution does not
> automatically migrate all associated data,
> connections, or tenant-specific configurations.

---

## 5. Validate Copilot Studio

If Copilot Studio agents were migrated or recreated:

- [ ] Agents are available in the destination.
- [ ] Agent instructions are correct.
- [ ] Knowledge sources are configured.
- [ ] Authentication works.
- [ ] Actions and tools are connected.
- [ ] Required environment variables are configured.
- [ ] Test conversations work.
- [ ] Publishing capabilities are verified if required.

> [!IMPORTANT]
> Copilot Studio licensing and capacity must be
> validated independently in the destination tenant.

---

## 6. Validate Integrations

Check any integrations used by your solutions.

| Integration | What to validate |
|---|---|
| Microsoft Graph | Authentication and API permissions |
| SharePoint REST APIs | URLs, permissions, and responses |
| Azure services | Endpoints, identities, and configuration |
| Power Automate | Connections, triggers, and actions |
| External APIs | Authentication and connectivity |
| SPFx | API access and application dependencies |

Also verify that scripts and applications no longer
depend on obsolete tenant IDs, domains, or accounts.

---

## 7. Run Functional Tests

For each important lab or PoC:

1. Open the solution in the destination.
2. Execute its main functionality.
3. Verify the expected result.
4. Check dependencies and integrations.
5. Record any issues.

Use the following table:

| Resource | Test | Result | Notes |
|---|---|---|---|
| SharePoint site | Open pages and documents | Pending | |
| SharePoint list | Read and create test items | Pending | |
| SPFx solution | Load and execute web part | Pending | |
| Power Automate flow | Execute test run | Pending | |
| Power App | Open and test functionality | Pending | |
| Copilot Studio agent | Run test conversation | Pending | |

Use **Pass**, **Fail**, **Blocked**, or **Not Applicable**
to record each result.

> [!CAUTION]
> Use non-sensitive test data and avoid
> unintended production changes.

---

## 8. Final Migration Sign-Off

Before considering the migration complete:

- [ ] Critical resources have been validated.
- [ ] Required content is available.
- [ ] Permissions have been reviewed.
- [ ] Applications and integrations work.
- [ ] Important issues have been resolved or documented.
- [ ] Required backups are securely stored.
- [ ] Resource owners have accepted the results.
- [ ] The destination works independently of the source.

### Validation Status

| Status | Meaning |
|---|---|
| **Passed** | All required checks completed successfully |
| **Passed with limitations** | Noncritical issues remain documented |
| **Blocked** | Critical issues prevent completion |

> [!WARNING]
> Do not delete or retire the source environment
> until critical resources have been validated
> and required data has been preserved.

---

## 9. Related Documentation

- [Legacy Sandbox Overview](legacy-sandbox-overview.md)
- [Migration Checklist](migration-checklist.md)
- [Environment Validation](../docs/07-environment-validation.md)
- [Troubleshooting](../docs/08-troubleshooting.md)

---

## Official Microsoft Resources

- [Legacy Sandbox Retirement FAQ](https://learn.microsoft.com/en-us/office/developer-program/legacy-subscription-retirement-faq)
- [Export Power Platform Solutions](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/export-solutions)
- [Microsoft 365 Developer Program](https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program)

---

**Previous:** [Migration Checklist](migration-checklist.md) |
**Home:** [README](../README.md)