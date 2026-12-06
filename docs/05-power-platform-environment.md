# 05 - Power Platform Environment

Learn how to select, create, and validate a Power Platform environment for Microsoft Copilot Studio development.

**Estimated reading time:** 4 minutes

> [!IMPORTANT]
> You don't need a Microsoft 365 E5 Developer Sandbox
> to use Copilot Studio.
>
> You need access to a suitable Power Platform environment,
> the required permissions, and an appropriate Copilot Studio
> license or trial.

---

## 1. What Is a Power Platform Environment?

A Power Platform environment is a workspace where you
create and manage:

- Copilot Studio agents
- Power Automate flows
- Power Apps
- Dataverse resources
- Connections and solutions

Each environment belongs to a Microsoft Entra tenant.

For development, use an isolated environment whenever possible.

> [!TIP]
> Avoid using production environments for experiments
> or testing new agents.

---

## 2. Check Your Existing Environments

Before creating a new environment, check whether
you already have one available.

### Step 1 - Open Power Apps

1. Open [Power Apps](https://make.powerapps.com/).
2. Sign in with your work or school account.
3. Find the environment selector.
4. Review the available environments.

You can also check your environments in
[Copilot Studio](https://copilotstudio.microsoft.com/).

### Step 2 - Identify a Suitable Environment

Look for an environment intended for development.

| Environment | Recommendation |
|---|---|
| Personal / Managed Developer | Good for individual development |
| Sandbox | Recommended for isolated testing |
| Trial | Useful for temporary evaluation |
| Production | Avoid for initial experiments |
| Default | Use cautiously; shared across the tenant |

> [!NOTE]
> Available environments depend on your account,
> licensing, permissions, and organizational policies.

**Already have a suitable environment?**

Skip to [Section 5 - Validate Your Environment](#5-validate-your-environment).

---

## 3. Create a Development Environment

If you don't have an appropriate environment,
choose one of the following options.

### Option A - Personal Environment

Microsoft introduced a new personal environment
experience for Power Platform makers.

Personal environments provide an isolated workspace
for building and testing apps, agents, and flows.

They are managed environments governed by
organizational policies.

Depending on your tenant configuration, a personal
environment may be created automatically when you
start using a supported Power Platform service.

**How to check:**

1. Open [Copilot Studio](https://copilotstudio.microsoft.com/).
2. Sign in with your organizational account.
3. Check the environment selector.
4. Look for your personal or developer environment.
5. Verify that you can access it.

If no personal environment is available, your
organization may restrict environment creation.

Read the
[Personal Environments documentation](https://learn.microsoft.com/en-us/power-platform/admin/personal-environments-overview).

> [!IMPORTANT]
> Starting November 15, 2026, new unmanaged developer
> environments can no longer be created.
>
> Review the current managed developer environment
> options before following older tutorials.

### Option B - Create an Environment Manually

If your account has the required permissions
and licensing:

1. Open the [Power Platform Admin Center](https://admin.powerplatform.microsoft.com/).
2. Navigate to **Manage > Environments**.
3. Select **New**.
4. Enter the environment details.
5. Select an appropriate environment type.
6. Configure Dataverse if required.
7. Review the settings and create the environment.

Example configuration:

| Setting | Example |
|---|---|
| Name | CopilotStudio-Dev |
| Region | Your preferred supported region |
| Type | Sandbox or Trial |
| Purpose | Copilot Studio development |
| Dataverse | Enable when required |

> [!WARNING]
> Environment creation depends on licensing,
> available capacity, and tenant policies.
>
> Creating an environment may not be available
> to every user.

See the
[official environment creation guide](https://learn.microsoft.com/en-us/power-platform/admin/create-environment).

### Option C - Use an Organizational Environment

If your organization manages Power Platform centrally:

1. Contact your Power Platform administrator.
2. Request access to an approved development environment.
3. Confirm your Copilot Studio licensing or trial access.
4. Verify your permissions.
5. Review applicable security and data policies.

You don't need to create a separate environment
if an appropriate one is already available.

---

## 4. Check Dataverse and Permissions

### Dataverse

Microsoft Dataverse provides data storage and
platform capabilities used by Power Platform.

Some Copilot Studio features require Dataverse
or specific Dataverse configurations.

Check whether your environment has the required
Dataverse capabilities for your scenario.

### Permissions

Your account must have the permissions required
to create and manage agents.

Common roles include:

- Environment Maker
- Environment Admin
- Dataverse security roles

> [!NOTE]
> Environment roles and Copilot Studio licensing
> are separate requirements.
>
> Having Environment Maker permissions does not
> automatically grant every Copilot Studio capability.

If you cannot create agents or access the environment,
contact your administrator.

---

## 5. Validate Your Environment

Now let's verify that your environment is accessible.

### Step 1 - Open Copilot Studio

1. Go to [Microsoft Copilot Studio](https://copilotstudio.microsoft.com/).
2. Sign in with your organizational account.
3. Open the environment selector.
4. Select your development environment.

### Step 2 - Confirm Access

Verify that:

- The expected environment is available.
- You can select the environment.
- Copilot Studio opens without access errors.
- Agent creation is available to your account.

> [!IMPORTANT]
> Do not assume that access to the Power Platform
> environment automatically includes a Copilot Studio
> license.
>
> Trial and licensing requirements must be verified
> separately.

---

## 6. Quick Checklist

Before continuing:

- [ ] I have access to a Microsoft Entra tenant.
- [ ] I have selected a development environment.
- [ ] I can access the environment.
- [ ] I have the required permissions.
- [ ] I have reviewed Dataverse requirements.
- [ ] I can open Copilot Studio.
- [ ] I understand any applicable licensing restrictions.

**All checked? You're ready for the next step!**

---

## 7. What's Next?

Continue to:

**[06 - Copilot Studio Setup](06-copilot-studio-setup.md)**

- [Power Platform Environments Overview](https://learn.microsoft.com/en-us/power-platform/admin/environments-overview)
- [Create and Manage Environments](https://learn.microsoft.com/en-us/power-platform/admin/create-environment)
- [Personal Environments](https://learn.microsoft.com/en-us/power-platform/admin/personal-environments-overview)
- [Control Environment Creation](https://learn.microsoft.com/en-us/power-platform/admin/control-environment-creation)
- [Work with Environments in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/environments-first-run-experience)

---

**Previous:** [04-m365-developer-sandbox.md](04-m365-developer-sandbox.md) |
**Next:** [06-copilot-studio-setup.md](06-copilot-studio-setup.md) |
**Home:** [../README.md](../README.md)