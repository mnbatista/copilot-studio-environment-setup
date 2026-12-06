# 07 - Environment Validation

Verify that your Microsoft Copilot Studio development environment is ready.

**Estimated time:** 3–5 minutes

> [!TIP]
> Already created a test agent in [Chapter 06](06-copilot-studio-setup.md)?
> You can reuse it for this validation.

---

## 1. Quick Validation

Complete the following checks:

| Check | How to verify | Result |
|---|---|---|
| Authentication | Sign in to [Copilot Studio](https://copilotstudio.microsoft.com/) | ☐ |
| Tenant | Confirm you're using the correct organization | ☐ |
| Environment | Select your development environment | ☐ |
| Permissions | Confirm you can create agents | ☐ |
| Agent creation | Create or open your test agent | ☐ |
| Agent testing | Send a message using the test panel | ☐ |
| Licensing | Confirm your trial or license is valid | ☐ |

> [!IMPORTANT]
> Passing these checks confirms basic development readiness.
> It does not guarantee that every connector, integration,
> publishing channel, or premium feature is available.

---

## 2. Test Your Agent

Open the **Environment Readiness Agent** created in
[Chapter 06](06-copilot-studio-setup.md).

### Test 1 - Basic Conversation

In the test panel, enter:

```text
Hello! What is your purpose?
```

**Expected result:**

The agent responds and explains its purpose.

### Test 2 - Instructions

Enter:

```text
Can you access my SharePoint files?
```

**Expected result:**

The agent should not claim access to SharePoint
unless that capability was explicitly configured.

> [!NOTE]
> AI-generated responses can vary.
> Evaluate the behavior rather than expecting
> an exact response.

### Test 3 - Save and Reopen

1. Save your agent.
2. Return to the agent list.
3. Open the agent again.
4. Confirm that its configuration is preserved.

**Expected result:**

The agent remains accessible with its saved configuration.

---

## 3. Optional Integration Checks

Depending on your development goals, you may also
need to validate additional Microsoft services.

| Service | What to check |
|---|---|
| SharePoint Online | Access to a test site and documents |
| Microsoft Teams | Appropriate access and publishing capabilities |
| Microsoft Graph | Required permissions and authentication |
| Power Automate | Ability to create and use supported flows |
| Dataverse | Required database features and permissions |
| Connectors | Availability and organizational policy restrictions |

These integrations are **not required** for the
basic environment validation.

> [!CAUTION]
> Use test data whenever possible.
> Do not expose confidential organizational information
> in development agents.

---

## 4. Troubleshooting

If a validation fails, use this table:

| Problem | What to check |
|---|---|
| Cannot sign in | Account, tenant, and authentication |
| Environment missing | Tenant selection and permissions |
| Cannot create agents | License, environment type, and security roles |
| Agent creation fails | Error details and environment configuration |
| Test panel unavailable | Agent experience and access restrictions |
| Agent doesn't respond | Agent configuration and service status |
| Integration fails | Connector permissions, authentication, and policies |

For additional guidance, see
[08 - Troubleshooting](08-troubleshooting.md).

---

## 5. Final Readiness Checklist

### Identity and Environment

- [ ] I can sign in to Copilot Studio.
- [ ] I am using the correct tenant.
- [ ] I can access my development environment.
- [ ] I have the required permissions.

### Agent Development

- [ ] I successfully created a test agent.
- [ ] I can open and edit the agent.
- [ ] I can test a conversation.
- [ ] I can save and reopen the agent.

### Licensing and Security

- [ ] I have verified my license or trial.
- [ ] I understand applicable billing restrictions.
- [ ] I am using appropriate test data.
- [ ] I have reviewed relevant organizational policies.

---

## 6. Validation Result

### ✅ Ready

If all required checks passed:

**Your environment is ready for basic Microsoft Copilot Studio development!**

You can start building agents and exploring
additional integrations.

### ⚠️ Action Required

If one or more required checks failed:

1. Identify the failed check.
2. Review the related configuration.
3. Follow the [troubleshooting guide](08-troubleshooting.md).
4. Repeat the validation.

> [!NOTE]
> Advanced scenarios involving SharePoint,
> Microsoft Graph, Teams, or other services
> may require additional permissions,
> licensing, or configuration.

---

## 7. What's Next?

**Everything working?**

Explore the official
[Microsoft Copilot Studio documentation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/).

**Something not working?**

Continue to:

[08 - Troubleshooting](08-troubleshooting.md)

---

## Official Microsoft Resources

- [Test Your Agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-test-bot)
- [Copilot Studio Environments](https://learn.microsoft.com/en-us/microsoft-copilot-studio/environments-first-run-experience)
- [Get Access to Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-licensing-subscriptions)

---

**Previous:** [06 - Copilot Studio Setup](06-copilot-studio-setup.md) |
**Next:** [08 - Troubleshooting](08-troubleshooting.md) |
**Home:** [README](../README.md)