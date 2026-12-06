# Legacy Sandbox Retirement Overview

## Purpose

Understand the retirement of legacy Microsoft 365 developer sandboxes and plan a safe transition without assuming that resources or entitlements transfer automatically.

## What is changing?

Microsoft is retiring subscriptions labeled **Legacy sandbox** on the Developer Program dashboard. According to Microsoft's retirement FAQ, eligible members receive a final renewal and can set up a replacement; members who are no longer eligible do not receive a renewal. The actual expiry date appears on the dashboard. Review Microsoft's current FAQ for the read-only recovery period, deletion schedule, and eligibility details; do not assume every sandbox has the same dates.

The replacement sandbox is a **new tenant with a new domain and tenant ID**. Nothing from the legacy sandbox transfers automatically. After deletion, Microsoft states that the legacy subscription cannot be restored.

## Plan before making changes

1. Check the source sandbox label, expiry date, and eligibility for a replacement. If you are not eligible, consider another approved destination and consult an administrator where needed.
2. Inventory resources, owners, dependencies, and tenant-specific settings while the source is accessible.
3. Decide what must be retained, and verify supported backup, export, redeployment, or recreation methods for each resource.
4. Provision and secure the destination only after confirming eligibility, access, licensing, costs, and approvals.
5. Move or recreate resources in dependency order, then validate them before the source expires.

Not every resource supports direct export and import. A solution export is not a complete tenant backup; connections, secrets, data, identities, and configuration may require separate handling. Use approved secure storage and do not commit sensitive exports or credentials.

> [!IMPORTANT]
> This section requires validation against the latest official Microsoft documentation.
>
> Confirm your own dashboard dates and eligibility, supported resource migration methods, and destination licensing before scheduling the move.

## Continue

- [Migration checklist](migration-checklist.md)
- [Post-migration validation](post-migration-validation.md)
- [Microsoft 365 developer sandbox](../docs/04-m365-developer-sandbox.md)

## Microsoft references

- [Retirement of legacy developer subscriptions](https://learn.microsoft.com/en-us/office/developer-program/legacy-subscription-retirement-faq)
- [Export Power Platform solutions](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/export-solutions)
