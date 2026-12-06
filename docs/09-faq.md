# 09 - Frequently Asked Questions (FAQ)

Quick answers to common questions about setting up a Microsoft Copilot Studio development environment.

**Estimated reading time:** 3 minutes

> [!NOTE]
> Microsoft licensing, eligibility, and environment
> provisioning options may change.
>
> Always verify current requirements using the
> official Microsoft documentation.

---

## 1. Getting Started

### Do I need a Microsoft 365 E5 Developer Sandbox?

**No.**

A Microsoft 365 E5 Developer Sandbox is optional.

You can develop with Copilot Studio using another
supported tenant and Power Platform environment,
provided you have the required access and licensing.

See [Prerequisites](02-prerequisites.md).

### Can I use a personal Microsoft account?

A personal Microsoft account can be used for
supported Microsoft 365 Developer Program registration.

However, Copilot Studio development generally
requires a work or school account associated
with a Microsoft Entra tenant.

See [Copilot Studio Setup](06-copilot-studio-setup.md).

### Can I use my company's Microsoft 365 tenant?

**Yes, if your organization permits it.**

Use an approved development environment and
follow your organization's security, licensing,
and data governance policies.

Avoid experimenting with production resources.

---

## 2. Microsoft 365 Developer Program

### Is the Microsoft 365 Developer Program free?

**Yes.**

Joining the program is free.

However, membership does not automatically qualify
you for a Microsoft 365 E5 Developer Sandbox.

See [Developer Program](03-m365-developer-program.md).

### Is the Microsoft 365 E5 Developer Sandbox free?

**Yes, for eligible developers.**

The updated provisioning model requires a valid
billing account for verification.

Optional paid subscriptions and services
may generate charges.

See [Developer Sandbox](04-m365-developer-sandbox.md).

### Do I need a credit card?

The updated E5 Developer Sandbox provisioning
process requires a valid billing account.

Creating or verifying that account may require
payment information.

This does not mean the free E5 Developer Sandbox
has a subscription charge.

Check the current Microsoft requirements before
providing payment information.

### Does Visual Studio Dev Essentials qualify me for E5?

**Not by itself.**

Eligible Visual Studio Professional Standard
and Enterprise Standard subscriptions may
provide access to an E5 Developer Sandbox.

See [Microsoft's Visual Studio eligibility guide](https://learn.microsoft.com/en-us/office/developer-program/join-with-visual-studio).

### Can I migrate my legacy sandbox directly?

**No.**

Legacy Microsoft 365 Developer Sandboxes cannot
be directly converted to the new model.

A replacement sandbox uses a different tenant,
and resources are not migrated automatically.

See [Legacy Sandbox Migration](../migration/legacy-sandbox-overview.md).

---

## 3. Power Platform Environments

### Do I need to create a new Power Platform environment?

**Not necessarily.**

If you already have access to a suitable
development environment, you can use it.

Otherwise, review the available environment
creation options.

See [Power Platform Environment](05-power-platform-environment.md).

### Can I use the Default environment?

Technically, some development scenarios may
be supported in the Default environment.

However, it is shared across the tenant.

For isolated development, use a dedicated
environment whenever possible.

### What happened to Power Apps Developer environments?

Microsoft changed the developer environment
provisioning model in November 2026.

New unmanaged developer environments can no
longer be created.

Managed developer and personal environments
are part of the updated experience.

See [Personal Environments](https://learn.microsoft.com/en-us/power-platform/admin/personal-environments-overview).

### Is Dataverse required?

**It depends on your scenario.**

Some Copilot Studio capabilities require
Dataverse or specific Dataverse configurations.

Check the requirements for the features
you intend to use.

---

## 4. Copilot Studio Licensing

### Does Microsoft 365 E5 include Copilot Studio?

**Not automatically.**

A Microsoft 365 E5 Developer Sandbox does not
automatically provide all Copilot Studio
licensing or capabilities.

Verify Copilot Studio access separately.

### Can I use Copilot Studio for free?

Microsoft offers trial access for eligible users.

Trial limitations apply.

See [Get Access to Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-licensing-subscriptions).

### Can I publish agents with a trial?

The individual Copilot Studio trial allows
creating and testing agents.

However, publishing is not available under
that trial entitlement.

Other licensing arrangements may support publishing.

### What are Copilot Credits?

Copilot Credits are units used to measure
consumption of supported Copilot Studio capabilities.

Consumption and billing depend on the
agent configuration and applicable entitlements.

See [Copilot Studio Licensing](https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing).

---

## 5. Development and Integrations

### Can I connect Copilot Studio to SharePoint?

**Yes.**

Copilot Studio supports SharePoint as a
knowledge source.

The agent must be configured appropriately,
and access to SharePoint content is subject
to user permissions and authentication.

See [SharePoint Knowledge Sources](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-sharepoint).

### Do I need Microsoft Teams?

**No.**

Teams is not required for basic agent development.

However, it may be useful for testing
supported integrations and publishing scenarios.

### Can I use Microsoft Graph or Power Automate?

**Yes, in supported scenarios.**

Additional permissions, connections,
licensing, and configuration may be required.

### How do I know my environment is ready?

Create a simple test agent and verify that
you can open, configure, save, and test it.

See [Environment Validation](07-environment-validation.md).

---

## 6. Troubleshooting

### Why can't I create an agent?

Common causes include:

- Missing Copilot Studio access
- Insufficient permissions
- Environment restrictions
- Unsupported configuration

See [Troubleshooting](08-troubleshooting.md).

### Why can't I see my environment?

Check:

1. Your Microsoft Entra tenant.
2. The environment selector.
3. Your environment permissions.
4. Organizational policiestista/copilot-studio-environment-setup/issues.

Contributions and corrections are welcome!

---

## Official Microsoft Resources

- [Microsoft Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/)
- [Microsoft 365 Developer Program](https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program)
- [Power Platform Environments](https://learn.microsoft.com/en-us/power-platform/admin/environments-overview)
- [Copilot Studio Licensing](https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing)

---

**Previous:** [08-troubleshooting.md](08-troubleshooting.md) |
**Home:** [../README.md](../README.md)