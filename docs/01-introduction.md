# 01 - Introduction

## Purpose

This guide helps you prepare a suitable Microsoft Copilot Studio development environment for building and testing agents. It is a foundation, not a substitute for current Microsoft documentation or applicable administrator instructions.

## Understand the layers

- **Account:** the identity you use to sign in; program membership and tenant administration can use different accounts.
- **Tenant:** the Microsoft Entra and Microsoft 365 organizational boundary containing users and subscriptions.
- **Power Platform environment:** a workspace within a tenant where resources are created and governed.
- **Copilot Studio access:** the entitlement, permissions, and potentially billing needed for the specific features you intend to use.

A developer sandbox can supply a separate tenant, but does not by itself guarantee Copilot Studio access. An approved organizational development environment can be an alternative.

## Choose a path

1. Identify the features you need and whether an appropriate environment is already available.
2. If using your organization, obtain approval and follow its security and data policies.
3. If considering a Microsoft 365 developer sandbox, check your eligibility and the current setup and billing requirements.
4. Confirm the Power Platform environment and Copilot Studio entitlements independently.
5. Validate access before development; do not use production resources or sensitive data without authorization.

## Continue

Start with [prerequisites](02-prerequisites.md). For a legacy sandbox, see the [migration overview](../migration/legacy-sandbox-overview.md).

## Microsoft reference

- [Microsoft 365 Developer Program](https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program)
- [Get access to Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-licensing-subscriptions)
