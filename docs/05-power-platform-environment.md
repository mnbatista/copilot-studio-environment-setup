# 05 - Power Platform Environment

## Purpose

Choose and verify a Power Platform environment for the planned Copilot Studio work. An environment belongs to a tenant and is distinct from a Microsoft 365 developer sandbox subscription.

## Prerequisites

- An authorized account in the chosen tenant.
- Access to an administrator who can confirm environment availability, permissions, governance, and any required Dataverse capacity where needed.
- Confirmation of the development scenario's required capabilities and environment type.

## Select or request an environment

1. Select an appropriate environment, obtaining administrator approval where required. Confirm that development and test activity is allowed there.
2. If an environment must be created, work with an authorized administrator to select an appropriate type, region, governance settings, and Dataverse configuration for your scenario.
3. Confirm that your account can access the environment and has the roles needed for your development tasks. Permissions can be affected by security groups and tenant policy.
4. Confirm any applicable licensing and billing before using premium features. A Power Apps Developer Plan or developer environment does not establish entitlement to all Copilot Studio capabilities.
5. Select the intended environment in Copilot Studio and confirm its name before creating or modifying resources.

Microsoft's developer environment guidance states that Developer Plan sign-up no longer automatically creates a developer environment after November 15, 2026. It also notes the deprecation of unmanaged developer environments. Ask your administrator about a suitable managed developer environment or other approved option; verify current licensing and governance requirements.

> [!IMPORTANT]
> This section requires validation against the latest official Microsoft documentation.
>
> Environment creation, managed environment requirements, Dataverse, security roles, and feature availability depend on current service policies and the selected scenario.

## Screenshot placeholder

A future, sanitized image may show the environment selector. No screenshot is currently supplied.

## Related documentation

- [Prerequisites](02-prerequisites.md)
- [Copilot Studio setup](06-copilot-studio-setup.md)
- [Technical readiness checklist](../checklists/environment-readiness-checklist.md)

## Microsoft reference

- [Create a developer environment with the Power Apps Developer Plan](https://learn.microsoft.com/en-us/power-platform/developer/create-developer-environment)
