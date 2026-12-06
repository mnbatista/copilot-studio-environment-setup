# 07 - Environment Validation

## Purpose

Perform a basic readiness check before building or testing agents. This page describes what to verify without implying that any test has already been performed.

## Prerequisites

- An authorized account, appropriate access and permissions, and a supported browser.
- An approved tenant and environment, with any required billing and test activity authorized.
- An approved test agent, or permission to create a disposable test agent.

## Basic check

1. Open [Copilot Studio](https://copilotstudio.microsoft.com) and sign in with the intended account.
2. Verify the tenant account and select the approved Power Platform environment. Confirm its name against your intended environment and any administrator instructions.
3. Confirm that the expected agent authoring experience opens. If no approved test agent is available or creation is not authorized, stop here and report the blocker.
4. Open the approved test agent or create a disposable one using the current Microsoft guidance for its agent type. Use only non-sensitive sample content.
5. Use the available test or preview experience to send a simple, non-sensitive message. Confirm that a response appears without an access or configuration error; do not treat an answer as proof that all integrations work.
6. Record the result, agent type, environment, and any sanitized error. Share relevant details with an administrator or support contact if needed, and follow applicable cleanup instructions for disposable resources.

Publishing is not required for this check. Testing may consume credits depending on the agent type and billing configuration. Do not publish, connect external data, or enable paid services without approval.

> [!IMPORTANT]
> This section requires validation against the latest official Microsoft documentation.
>
> The creation and test interface, permissions, and billing differ by agent harness and can change. Confirm the intended flow before running the test.

## Screenshot placeholder

A future, sanitized image may illustrate environment selection and the test interface. No screenshot is currently supplied.

## If a check fails

Use [troubleshooting](08-troubleshooting.md) and report the specific blocked step. Complete the [technical readiness checklist](../checklists/environment-readiness-checklist.md).

## Microsoft references

- [Get access to Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-licensing-subscriptions)
- [Test an agent powered by the Microsoft Copilot harness](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-test-bot)
