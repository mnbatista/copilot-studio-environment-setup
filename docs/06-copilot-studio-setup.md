# 06 - Microsoft Copilot Studio Setup

Learn how to access Microsoft Copilot Studio, select your development environment, and verify that you can create and test agents.

**Estimated reading time:** 4 minutes

> [!IMPORTANT]
> Microsoft Copilot Studio requires an appropriate
> license, trial, or supported access entitlement.
>
> Having a Microsoft 365 E5 Developer Sandbox
> does not automatically grant Copilot Studio access.

---

## 1. Before You Start

Make sure you have:

- [ ] A Microsoft Entra work or school account.
- [ ] Access to a Microsoft Entra tenant.
- [ ] A suitable Power Platform environment.
- [ ] Appropriate Copilot Studio access.
- [ ] Permissions to create agents.

**Missing an environment?**

Follow [05 - Power Platform Environment](05-power-platform-environment.md).

---

## 2. Access Microsoft Copilot Studio

### Step 1 - Open Copilot Studio

1. Open [Microsoft Copilot Studio](https://copilotstudio.microsoft.com/).
2. Sign in with your work or school account.
3. Complete any required authentication.
4. Wait for the Copilot Studio home page to load.

> [!TIP]
> If your account belongs to multiple organizations,
> confirm that you're using the correct tenant.

### Step 2 - Check Your Access

Depending on your account, you may:

| Result | What to do |
|---|---|
| Copilot Studio opens successfully | Continue to environment selection |
| Trial registration is offered | Review eligibility and trial limitations |
| License required | Check your licensing options |
| Access denied | Contact your administrator |
| No suitable environment | Review your Power Platform configuration |

### Don't Have a Copilot Studio License?

Microsoft provides trial access for eligible users.

1. Review the [Copilot Studio access requirements](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-licensing-subscriptions).
2. Check whether a trial is available for your account.
3. Follow the official registration instructions.
4. Return to Copilot Studio after completing registration.

> [!NOTE]
> The individual Copilot Studio trial supports creating
> and testing agents.
>
> However, publishing agents is not available
> under this trial.

---

## 3. Select Your Development Environment

Copilot Studio agents are created inside
Power Platform environments.

### Step 1 - Open the Environment Selector

1. Open Copilot Studio.
2. Locate the environment selector.
3. Review the available environments.
4. Select your intended development environment.

### Step 2 - Verify Your Environment

Confirm that:

- The environment belongs to the correct tenant.
- The environment is intended for development.
- You have permission to create agents.
- Required Dataverse capabilities are available.

> [!IMPORTANT]
> Not every environment supports every Copilot Studio
> feature or agent type.
>
> Environment availability depends on licensing,
> permissions, configuration, and organizational policies.

If your environment is missing, see the
[official environment documentation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/environments-first-run-experience).

---

## 4. Create a Test Agent

Let's create a simple agent to confirm that
your development environment works.

> [!NOTE]
> Copilot Studio supports different agent-building
> experiences.
>
> The available options depend on your environment,
> licensing, and selected agent experience.

### Step 1 - Start Creating an Agent

1. Open Copilot Studio.
2. Select your development environment.
3. Open the agent creation experience.
4. Choose an available agent creation option.

For this validation, use a simple agent
without external integrations.

### Step 2 - Configure the Agent

Use the following example:

**Name:**

`Environment Readiness Agent`

**Description:**

`A simple agent used to validate a Microsoft Copilot Studio development environment.`

**Instructions:**

```text
You are an assistant used to validate a
Microsoft Copilot Studio development environment.

Respond clearly and concisely.

When asked about your purpose, explain that
you are a test agent created to verify that
the development environment is working.

Do not claim access to external systems,
files, or organizational data.
```

Save or create the agent using the options
available in your Copilot Studio experience.

> [!TIP]
> You don't need SharePoint, Microsoft Graph,
> Power Automate, or external connectors
> for this initial validation.

---

## 5. Test Your Agent

Once your agent is created, open the
available test or preview experience.

### Step 1 - Start a Test Conversation

Enter:

```text
Hello! What is your purpose?
```

Expected behavior:

The agent should explain that it was created
to validate the development environment.

### Step 2 - Test a Second Question

Enter:

```text
What can you help me with?
```

The agent should respond consistently
with its configured instructions.

> [!NOTE]
> Agent responses are generated dynamically.
> The exact wording may vary.

### Step 3 - Confirm the Results

Verify that:

- The agent was created successfully.
- The agent can be opened.
- The test interface is available.
- The agent responds to messages.
- No blocking authentication or permission errors occur.

> [!IMPORTANT]
> Depending on the selected agent experience and
> billing configuration, building or testing agents
> may consume Copilot Credits.
>
> Review applicable billing and consumption policies
> before running extensive tests.

---

## 6. Common Setup Issues

| Issue | Possible cause | Recommended action |
|---|---|---|
| Cannot access Copilot Studio | Missing entitlement or restricted access | Verify licensing and permissions |
| Environment not visible | Wrong tenant or insufficient permissions | Check environment access |
| Cannot create agents | Unsupported environment or missing permissions | Review environment configuration |
| Trial unavailable | Eligibility or organizational restrictions | Review official trial requirements |
| Agent creation fails | Environment configuration or service issue | Review the error and contact your administrator |
| Test panel unavailable | Agent experience or access limitations | Check the relevant Microsoft documentation |

For additional guidance, see
[08 - Troubleshooting](08-troubleshooting.md).

---

## 7. Quick Checklist

Your environment is ready when:

- [ ] I can sign in to Copilot Studio.
- [ ] I can select my development environment.
- [ ] I have permission to create agents.
- [ ] I successfully created a test agent.
- [ ] I can open the agent.
- [ ] I can test a conversation.
- [ ] I understand any applicable trial or billing restrictions.

**All checked? Your Copilot Studio development environment is ready for basic agent development!**

---

## 8. What's Next?

Continue to:

**[07 - Environment Validation](07-environment-validation.md)**

Next, you'll perform the final readinessrces

- [Microsoft Copilot Studio Documentation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/)
- [Get Access to Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-licensing-subscriptions)
- [Copilot Studio Licensing](https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing)
- [Work with Power Platform Environments](https://learn.microsoft.com/en-us/microsoft-copilot-studio/environments-first-run-experience)
- [Create and Delete Agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-first-bot)
- [Test Your Agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-test-bot)

---

**Previous:** [05-power-platform-environment.md](05-power-platform-environment.md) |
**Next:** [07-environment-validation.md](07-environment-validation.md) |
**Home:** [../README.md](../README.md)