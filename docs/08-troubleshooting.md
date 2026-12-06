# 08 - Troubleshooting

## Purpose

Identify common preparation blockers and route them to the right owner. The checks below are diagnostic starting points, not guarantees of a fix.

## Before troubleshooting

Note the affected step, approximate time, browser, intended tenant and environment, and a sanitized error message. Never send passwords, tokens, full tenant identifiers, or sensitive screenshots in public issues.

## Common issues

| Symptom | Check or next action |
| --- | --- |
| No sandbox setup option | Check [program eligibility](03-m365-developer-program.md), the dashboard, and Microsoft's current guidance. Consider an approved alternative if you do not qualify. |
| Sandbox setup blocked by billing | Review Microsoft's sandbox setup requirements and contact the billing account owner. Do not bypass verification or use an account without permission. |
| Cannot sign in | Confirm the intended account and tenant, then contact your administrator if access or authentication is blocked. |
| Trial sign-up unavailable | Check trial eligibility and whether your administrator blocks self-service sign-up; ask about an approved license or alternative. |
| Environment missing | Confirm tenant, environment name, membership, security group, and permissions with the administrator. |
| Copilot Studio opens but authoring is blocked | Confirm the intended agent type, assigned access, environment roles, and tenant policy with the administrator. |
| Test fails or billing is unclear | Stop the test; capture a sanitized error and check configuration, permissions, and approved billing with the responsible administrator if needed. |
| Legacy sandbox near expiration | Check the actual dashboard expiry date and follow the [migration checklist](../migration/migration-checklist.md). |

> [!IMPORTANT]
> This section requires validation against the latest official Microsoft documentation.
>
> Error messages and resolution steps depend on the service, tenant policy, region, and licensing scenario.

## Escalation

For access or configuration blockers, contact the responsible administrator or support contact privately with the failed step and sanitized details. For service or billing issues, contact the responsible administrator or Microsoft support through the appropriate approved channel. For documentation errors, see [contribution guidelines](../CONTRIBUTING.md).

## Related documentation

- [Environment validation](07-environment-validation.md)
- [FAQ](09-faq.md)

## Microsoft references

- [Copilot Studio access and trial issues](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-licensing-subscriptions)
- [Developer sandbox setup and troubleshooting](https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program-get-started)
