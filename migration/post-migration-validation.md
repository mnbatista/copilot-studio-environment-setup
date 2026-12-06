# Post-Migration Validation

## Purpose

Verify that the destination tenant and required resources work independently before the legacy sandbox expires. A successful import alone does not establish that all data, permissions, and integrations work.

## Prerequisites

- A completed [resource inventory and migration checklist](migration-checklist.md).
- Authorized testers and an approved destination environment.
- Permission to run tests and an understanding of any usage charges.

## Validation checklist

- [ ] Confirm the destination tenant, domain, accounts, groups, roles, and required licenses.
- [ ] Confirm environment type, region, Dataverse configuration, policies, and approved billing.
- [ ] Verify recreated app registrations, redirect URIs, API permissions, consent, and new credentials without exposing secrets.
- [ ] Check SharePoint sites, lists, files, access permissions, and representative content against the inventory.
- [ ] Check Power Platform solutions, apps, flows, data, connection references, environment variables, and dependencies.
- [ ] Open each required Copilot Studio agent and verify its instructions, knowledge sources, actions, authentication, and channel configuration as applicable.
- [ ] Run an approved, non-sensitive end-to-end test of the required scenario and verify the expected result.
- [ ] Confirm that integrations, scripts, and pipelines no longer depend on obsolete tenant IDs, domains, application IDs, or source accounts.
- [ ] Record gaps and evidence securely, obtain resource-owner approval, and resolve outstanding blockers before source expiry.

> [!IMPORTANT]
> This section requires validation against the latest official Microsoft documentation.
>
> Validate each resource with the guidance for its agent type and services; successful tests in one environment do not guarantee identical permissions or capabilities elsewhere.

## Related documentation

- [Legacy sandbox overview](legacy-sandbox-overview.md)
- [Environment validation](../docs/07-environment-validation.md)
- [Troubleshooting](../docs/08-troubleshooting.md)

## Microsoft reference

- [Legacy subscription retirement FAQ](https://learn.microsoft.com/en-us/office/developer-program/legacy-subscription-retirement-faq)
