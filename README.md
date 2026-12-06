# Microsoft Copilot Studio: Development Environment Setup Guide

Practical guidance for preparing, configuring, and validating a development environment for Microsoft Copilot Studio.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Topic: Microsoft Copilot Studio](https://img.shields.io/badge/topic-Microsoft%20Copilot%20Studio-5B5FC7)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/)
[![Topic: Microsoft 365](https://img.shields.io/badge/topic-Microsoft%20365-0078D4)](https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program)
[![Topic: Power Platform](https://img.shields.io/badge/topic-Power%20Platform-742774)](https://learn.microsoft.com/en-us/power-platform/developer/create-developer-environment)
[![Reference: Microsoft Learn](https://img.shields.io/badge/reference-Microsoft%20Learn-0078D4)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/)

## Overview

This independent, community-driven repository provides practical, step-by-step guidance for setting up, configuring, and validating a **Microsoft Copilot Studio development environment**. Use it for self-directed development, project preparation, hands-on labs, or technical workshops.

Explore how Microsoft 365, Power Platform, and Copilot Studio fit together. Choose an appropriate tenant and environment, verify prerequisites and licensing, configure access, validate your setup, and troubleshoot blockers. The guide also covers planning a legacy sandbox migration. Product interfaces, eligibility, and licensing can change; verify current Microsoft guidance and applicable organizational policies before making changes.

### Project objectives

- Support self-service setup and configuration for Copilot Studio development.
- Explain the separate account, tenant, environment, permission, and licensing decisions.
- Provide repeatable readiness checks and a starting point for legacy sandbox migration.
- Share an accessible technical reference with the global Microsoft developer community.

### Who is this guide for?

Developers, makers, consultants, administrators, solution architects, and anyone preparing a safe development environment for Copilot Studio.

### What you will learn

- How to evaluate development and trial options without treating them as interchangeable.
- How to review Microsoft 365 Developer Program eligibility and prepare a Power Platform environment.
- How to check access, environment selection, permissions, and a basic agent test.
- How to identify and troubleshoot setup or licensing blockers.
- How to plan a move from a legacy developer sandbox and validate the destination.

---

## Quick Start

1. **Review prerequisites:** Check accounts, permissions, browser support, and licensing in the [prerequisites guide](docs/02-prerequisites.md). New to the concepts? Start with the [introduction](docs/01-introduction.md).
2. **Select an environment setup path:** Review the [Developer Program](docs/03-m365-developer-program.md) and [developer sandbox](docs/04-m365-developer-sandbox.md) guides if that route suits you, or use an approved organizational environment.
3. **Prepare the Power Platform environment:** Select or request a suitable [Power Platform environment](docs/05-power-platform-environment.md).
4. **Configure Copilot Studio access:** Verify the appropriate entitlement, permissions, and any approved billing in the [Copilot Studio setup guide](docs/06-copilot-studio-setup.md).
5. **Validate the environment:** Follow the [environment validation guide](docs/07-environment-validation.md) to check access and perform an approved basic test.
6. **Complete the getting started checklist:** Use the [getting started checklist](checklists/getting-started-checklist.md) and resolve or report any blockers.

## Environment Setup Paths

The following options address different layers of your setup. Choose a path based on your eligibility, development requirements, and applicable organizational policies.

| Option | What it is | What to verify |
| --- | --- | --- |
| **Microsoft 365 Developer Program** | A developer program; membership and sandbox eligibility are separate. | Current eligibility and onboarding. |
| **Microsoft 365 E5 Developer Sandbox** | A qualifying developer subscription and separate tenant for development and testing. | Eligibility, billing verification, expiration, and separate service entitlements. |
| **Power Platform development environment** | A workspace within a tenant for resources and solutions. | Environment type, provisioning, governance, Dataverse needs, and access. |
| **Copilot Studio trial or licensed access** | A service entitlement and, where applicable, a billing arrangement for specific capabilities. | Trial eligibility and limits, licensing, usage charges, and tenant policies. |
| **Existing organizational environment** | A development environment provided by an organization. | Permission to use it, appropriate access and licensing, data handling, and cost approval. |

> [!IMPORTANT]
> These options are **not interchangeable**. A Microsoft 365 E5 Developer Sandbox does not automatically grant the Copilot Studio licensing or capabilities required for your scenario. Verify each requirement independently in the [prerequisites guide](docs/02-prerequisites.md).

## Documentation

### Setup and validation

| Guide | Purpose |
| --- | --- |
| [01 - Introduction](docs/01-introduction.md) | Understand the scope and concepts. |
| [02 - Prerequisites](docs/02-prerequisites.md) | Check accounts, licensing, browser, and permissions. |
| [03 - Microsoft 365 Developer Program](docs/03-m365-developer-program.md) | Review membership and sandbox eligibility. |
| [04 - Microsoft 365 developer sandbox](docs/04-m365-developer-sandbox.md) | Plan and verify a qualifying sandbox. |
| [05 - Power Platform environment](docs/05-power-platform-environment.md) | Select and verify a suitable environment. |
| [06 - Copilot Studio setup](docs/06-copilot-studio-setup.md) | Confirm an appropriate access path. |
| [07 - Environment validation](docs/07-environment-validation.md) | Perform a basic readiness check. |
| [08 - Troubleshooting](docs/08-troubleshooting.md) | Identify common blockers and escalation paths. |
| [09 - FAQ](docs/09-faq.md) | Find concise answers to common questions. |

### Migration and readiness

| Guide | Purpose |
| --- | --- |
| [Legacy sandbox overview](migration/legacy-sandbox-overview.md) | Understand retirement and destination planning. |
| [Migration checklist](migration/migration-checklist.md) | Inventory, back up, and move supported resources. |
| [Post-migration validation](migration/post-migration-validation.md) | Verify the destination before retiring the source. |
| [Getting started checklist](checklists/getting-started-checklist.md) | Check prerequisites, access, and setup blockers. |
| [Environment readiness checklist](checklists/environment-readiness-checklist.md) | Validate technical access and the approved environment. |

### Additional resources

| Resource | Purpose |
| --- | --- |
| [PowerShell scripts](scripts/powershell/README.md) and [samples](scripts/samples/README.md) | Guidance for future automation and samples. |
| [Images](assets/images/README.md) and [diagrams](assets/diagrams/README.md) | Guidelines for future visual assets. |

---

## Validate Your Development Environment

Prepare and validate your environment before building or testing agents. Use these checklists to confirm that your account, environment, permissions, and Copilot Studio access are ready:

- [Getting started checklist](checklists/getting-started-checklist.md)
- [Environment readiness checklist](checklists/environment-readiness-checklist.md)

> [!TIP]
> Resolve access, licensing, or other blockers with the appropriate administrator or support contact. Do not share passwords, tokens, or sensitive tenant data.

## Legacy Sandbox Migration

If you use a legacy Microsoft 365 Developer Sandbox, check its status and expiry date and prepare for a replacement or another approved environment when necessary. A replacement sandbox is a separate tenant; **resources and settings do not migrate automatically**. Supported migration and recreation methods vary by resource.

- [Legacy sandbox overview](migration/legacy-sandbox-overview.md)
- [Migration checklist](migration/migration-checklist.md)
- [Post-migration validation](migration/post-migration-validation.md)

## Official Microsoft Resources

Use Microsoft Learn as the primary source for current product requirements and procedures:

- [Microsoft 365 Developer Program: eligibility and onboarding](https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program)
- [Set up a Microsoft 365 developer sandbox](https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program-get-started)
- [Retirement of legacy developer subscriptions](https://learn.microsoft.com/en-us/office/developer-program/legacy-subscription-retirement-faq)
- [Power Apps Developer Plan and developer environments](https://learn.microsoft.com/en-us/power-platform/developer/create-developer-environment)
- [Get access to Microsoft Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-licensing-subscriptions)
- [Copilot Studio standard harness licensing and billing](https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing)

## Contributing

Community contributions are welcome. Share corrections, improve the documentation, or suggest verified Microsoft references. Read the [contribution guidelines](CONTRIBUTING.md) before opening an issue or pull request, and see the [changelog](CHANGELOG.md) for notable changes.

## About the Author

**Maycon Batista** is a Microsoft 365 and AI solutions professional focused on development, architecture, automation, and technical knowledge sharing.

Areas of expertise: Microsoft 365, Microsoft Copilot Studio, Power Platform, AI solutions, Modern Workplace, and solution architecture.

LinkedIn: [maycon-novaes](https://www.linkedin.com/in/maycon-novaes/)

## Disclaimer

This is an independent, community-driven project. It is not affiliated with or endorsed by Microsoft. Microsoft product names and trademarks belong to their respective owners. This guide is informational and does not replace official documentation, licensing terms, or organizational guidance.

## License

This project is distributed under the [MIT License](LICENSE).
