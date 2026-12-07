# 04 - Microsoft 365 Developer Sandbox

Learn how to provision a Microsoft 365 E5 Developer Sandbox using the updated Microsoft 365 Developer Program.

**Estimated reading time:** 4 minutes

> [!IMPORTANT]
> The Microsoft 365 E5 Developer Sandbox is free for eligible developers.
>
> The new provisioning model requires billing account verification.
> Optional paid services may generate charges.
>
> Copilot Studio licensing is not automatically included.

---

## 1. Before You Start

Make sure you have:

- [ ] Joined the Microsoft 365 Developer Program.
- [ ] Confirmed your eligibility for an E5 Developer Sandbox.
- [ ] Access to the Developer Program Dashboard.
- [ ] A valid billing account or authorization to create one.
- [ ] Reviewed the Microsoft 365 Developer Program terms.

**Not registered yet?**

Follow the [Microsoft 365 Developer Program guide](03-m365-developer-program.md).

> [!NOTE]
> Microsoft 365 Developer Sandbox subscriptions are intended
> for development and testing, not production workloads.

---

## 2. Start Sandbox Provisioning

### Step 1 - Open Your Developer Dashboard

1. Open the [Microsoft 365 Developer Dashboard](https://developer.microsoft.com/microsoft-365/profile).
2. Sign in with your Developer Program account.
3. Locate **Set up E5 subscription**.
4. Select the option to begin provisioning.

If the option is unavailable, review your
[Developer Program eligibility](03-m365-developer-program.md#3-check-your-sandbox-eligibility).

### Step 2 - Review the Sandbox Configuration

The new provisioning experience includes an instant sandbox
with optional add-on purchase capabilities.

![Microsoft 365 E5 Sandbox Setup](../assets/images/developer-program/05-e5-sandbox-setup.png)

The instant sandbox includes a preconfigured Microsoft 365
development environment with sample users and data.

Depending on the current provisioning experience,
the sandbox may include:

- Microsoft 365 E5 developer subscription
- SharePoint Online
- Microsoft Teams
- Microsoft Exchange Online
- Microsoft Graph development capabilities
- Sample users and organizational data

Review the available configuration and select **Next**.

> [!TIP]
> An instant sandbox is useful when you want a ready-to-use
> Microsoft 365 environment without manually configuring
> every development resource.

---

## 3. Configure Billing Verification

The updated Developer Program requires a valid billing
account during sandbox provisioning.

### Step 3 - Select Your Data Region

1. Select the country or region for your data center.
2. Review the available billing accounts.
3. Select an appropriate billing account.
4. Complete the billing profile and invoice section fields.

![Sandbox Billing Verification](../assets/images/developer-program/06-billing-verification.png)

> [!WARNING]
> Your data center region cannot be changed after signup.
>
> Verify your selection before continuing.

### Step 4 - Create a Billing Account (If Required)

If you don't have an available billing account,
select **Create a new billing account**.

Microsoft may request:

- Account and contact information
- Billing address
- Billing profile details
- Payment information
- Acceptance of applicable terms

Follow the instructions displayed by Microsoft.

> [!IMPORTANT]
> A billing account is required for verification,
> but the Microsoft 365 E5 Developer Sandbox itself
> remains free for eligible developers.
>
> Charges apply when you choose to purchase
> optional paid subscriptions or add-ons.
>
> If using an organizational account, make sure
> you are authorized to create or use the billing account.

For details, see the
[official sandbox setup documentation](https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program-get-started).

---

## 4. Complete Sandbox Setup

After billing verification, follow the remaining
instructions in the provisioning wizard.

The process may require you to:

1. Confirm the sandbox configuration.
2. Create or confirm the administrator account.
3. Configure administrator credentials.
4. Complete any additional verification.
5. Submit the provisioning request.

> [!NOTE]
> The exact steps may vary depending on the current
> Microsoft provisioning experience.
>
> This guide has been documented through the billing
> verification stage. The remaining provisioning steps
> have not yet been independently validated for this guide.

---

## 5. Verify Your Sandbox

Once provisioning is complete, return to the
[Developer Program Dashboard](https://developer.microsoft.com/microsoft-365/profile).

Verify that your subscription appears.

Then check the following services:

| Service | URL |
|---|---|
| Microsoft 365 Admin Center | https://admin.microsoft.com/ |
| Microsoft Entra Admin Center | https://entra.microsoft.com/ |
| SharePoint Admin Center | https://admin.microsoft.com/sharepoint |
| Power Platform Admin Center | https://admin.powerplatform.microsoft.com/ |
| Copilot Studio | https://copilotstudio.microsoft.com/ |

Sign in with the appropriate sandbox account.

> [!IMPORTANT]
> Your Developer Program membership account and
> sandbox administrator account are different identities.
>
> Use the sandbox administrator account when accessing
> services inside your development tenant.

### Quick Validation Checklist

- [ ] Sandbox subscription is visible in the dashboard.
- [ ] Administrator authentication works.
- [ ] Microsoft 365 Admin Center is accessible.
- [ ] SharePoint Online is available.
- [ ] Microsoft Teams is available.
- [ ] Power Platform environment access has been checked.
- [ ] Copilot Studio licensing and access have been verified separately.

---

## 6. Sandbox Renewal

Microsoft 365 E5 Developer Sandboxes are temporary
development subscriptions.

Under the updated model:

- Renewal eligibility is evaluated every 60 days.
- Renewal depends on qualifying development activity.
- Inactive subscriptions may expire.
- The sandbox must be used for development and testing.

> [!TIP]
> Monitor your Developer Program Dashboard regularly
> and keep backups of important development resources.

See the
[Microsoft 365 Developer Program FAQ](https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program-faq)
for current renewal requirements.

---

## 7. Migrating from a Legacy Sandbox?

Microsoft is retiring legacy developer sandboxes.

Legacy subscriptions cannot be directly converted
to the new model.

A replacement sandbox uses:

- A new Microsoft Entra tenant
- A new tenant ID
- A new tenant domain
- New service configurations

Existing resources are not migrated automatically.

**Before your legacy sandbox expires:**

1. Inventory important resources.
2. Back up supported data and configurations.
3. Identify applications and integrations to recreate.
4. Provision a replacement environment if eligible.
5. Validate the new environment before retiring the old one.

Follow the
[Legacy Sandbox Migration Guide](../migration/legacy-sandbox-overview.md).

---

## 8. What If You Cannot Provision a Sandbox?

Not every Developer Program member qualifies
for an E5 Developer Sandbox.

If provisioning is unavailable, consider:

- An existing Microsoft 365 development tenant
- An approved organizational environment
- An eligible Microsoft 365 trial
- A licensed Microsoft 365 environment

Remember that Microsoft 365 and Copilot Studio
have separate licensing requirements.

Review the [Prerequisites](02-prerequisites.md)
before selecting an alternative.

---

## 9. What's Next?

Your Microsoft 365 development tenant is ready?

Continue to:

**[05 - Power Platform Environment](05-power-platform-environment.md)**

Next, you will learn how to identify and configure
a suitable Power Platform environment for Copilot Studio.

---

## Official Microsoft Resources

- [Set up a Microsoft 365 Developer Sandbox](https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program-get-started)
- [Microsoft 365 Developer Program](https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program)
- [Developer Program FAQ](https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program-faq)
- [Developer Program Updates - November 2026](https://devblogs.microsoft.com/microsoft365dev/microsoft-365-developer-program-updates-new-sandbox-options-and-retirement-of-legacy-sandboxes/)
- [Legacy Sandbox Retirement FAQ](https://learn.microsoft.com/en-us

---

**Previous:** [03 - Developer Program](03-m365-developer-program.md) |
**Next:** [05 - Power Platform Environment](05-power-platform-environment.md) |
**Home:** [README](../README.md)