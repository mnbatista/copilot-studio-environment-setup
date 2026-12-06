# 08 - Troubleshooting

Having trouble setting up Microsoft Copilot Studio?

Find your issue below and follow the recommended steps.

**Estimated reading time:** 3 minutes

> [!TIP]
> Start with the symptom that matches your issue.
> You don't need to read the entire page.

---

## 1. Quick Troubleshooting Guide

| Problem | What to check | Solution |
|---|---|---|
| Cannot sign in | Account and tenant | Use the correct work or school account |
| Copilot Studio unavailable | License or trial | Verify your access entitlement |
| Environment missing | Tenant and permissions | Check the environment selector |
| Cannot create environment | Licensing and tenant policies | Contact your Power Platform admin |
| Cannot create agents | Permissions and environment | Verify maker access |
| Agent creation fails | Environment configuration | Review the error details |
| Agent doesn't respond | Agent configuration | Check instructions and test panel |
| Cannot publish agent | Trial, licensing, or capacity | Review publishing requirements |
| SharePoint returns no results | Permissions and authentication | Verify access to the source |
| Connector blocked | Data policies | Contact your administrator |

---

## 2. Sign-In and Access Issues

### Cannot Sign In to Copilot Studio

1. Open [Copilot Studio](https://copilotstudio.microsoft.com/).
2. Confirm you're using the correct work or school account.
3. Check whether you're signed in to the correct organization.
4. Try an updated supported browser.
5. Review any error message.

If the problem persists, contact your administrator.

**Reference:**
[Get access to Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-licensing-subscriptions)

### Copilot Studio Trial Is Unavailable

Possible reasons include:

- Account eligibility restrictions
- Organizational policies
- Unsupported account type
- Existing licensing or trial conditions

**What to do:**

1. Review the official trial requirements.
2. Confirm your account type.
3. Check whether your organization provides Copilot Studio access.
4. Contact your administrator if necessary.

> [!NOTE]
> A Microsoft 365 E5 Developer Sandbox does not
> automatically include Copilot Studio licensing.

---

## 3. Environment Issues

### My Environment Is Missing

1. Confirm the correct Microsoft Entra tenant.
2. Open the environment selector in Copilot Studio.
3. Check whether the environment exists.
4. Verify your access permissions.

If you have administrative access, review the environment in the
[Power Platform admin center](https://admin.powerplatform.microsoft.com/).

### I Cannot Create an Environment

Environment creation may be restricted by:

- Licensing
- Available capacity
- Tenant settings
- Administrative policies

> [!IMPORTANT]
> New unmanaged developer environments can no longer
> be created starting November 15, 2026.
>
> Review the current managed developer and personal
> environment options.

**Reference:**
[Control environment creation](https://learn.microsoft.com/en-us/power-platform/admin/control-environment-creation)

### I Cannot Create an Agent

Check:

- Copilot Studio access
- Environment permissions
- Required security roles
- Environment configuration

If you don't have the required permissions,
request access from your administrator.

**Reference:**
[Work with environments in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/environments-first-run-experience)

---

## 4. Agent Testing Issues

### My Agent Doesn't Respond

Try these checks:

1. Open the agent in Copilot Studio.
2. Confirm that the agent was saved successfully.
3. Review its instructions.
4. Start a new test conversation.
5. Test with a simple question.

Example:

```text
Hello! What is your purpose?
```

If the issue continues, review any error messages
or configuration warnings.

### My Agent Gives Unexpected Answers

Check:

- Agent instructions
- Configured knowledge sources
- Available tools and actions
- Authentication settings
- Generative AI configuration

> [!TIP]
> Start with a simple agent without external
> integrations before testing advanced features.

---

## 5. Licensing and Publishing Issues

### I Can Create Agents but Cannot Publish

The individual Copilot Studio trial allows
creating and testing agents but does not
include publishing rights.

Other publishing issues may involve:

- Missing user entitlement
- Insufficient capacity
- Unsupported publishing configuration
- Organizational restrictions

**What to do:**

1. Verify your Copilot Studio license.
2. Review the applicable capacity or billing configuration.
3. Check the publishing error.
4. Contact your administrator if required.

**Reference:**
[Copilot Studio billing and licensing FAQ](https://learn.microsoft.com/en-us/microsoft-copilot-studio/faq-billing-licensing)

### Copilot Credits or Billing Issues

Copilot Studio uses different billing and
licensing models depending on the scenario.

Before enabling paid capabilities:

- Verify your entitlement.
- Review available capacity.
- Check usage and billing settings.
- Confirm any required organizational approval.

**Reference:**
[Copilot Studio licensing](https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing)

---

## 6. SharePoint and Connector Issues

### SharePoint Knowledge Source Returns No Results

If your agent uses SharePoint as a knowledge source:

1. Confirm that the SharePoint site or list exists.
2. Verify that the user has permission to access the content.
3. Check the configured SharePoint URL.
4. Review the agent's authentication settings.
5. Check applicable knowledge source limitations.

> [!IMPORTANT]
> SharePoint knowledge sources respect user permissions.
>
> Users cannot retrieve content they are not authorized
> to access through the supported permission-aware experience.

**Reference:**
[Add SharePoint as a knowledge source](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-sharepoint)

### A Connector Is Blocked

Your organization may restrict connectors
through Power Platform data policies.

**What to do:**

1. Identify the blocked connector.
2. Review the error message.
3. Check whether the connector is permitted.
4. Contact your Power Platform administrator.

> [!CAUTION]
> Do not bypass organizational security policies
> to enable a blocked connector.

---

## 7. Microsoft 365 Developer Sandbox Issues

### I Cannot Provision an E5 Developer Sandbox

Check:

- Developer Program membership
- Sandbox eligibility
- Available provisioning options
- Billing verification requirements

Remember:

**Joining the Developer Program does not guarantee
eligibility for an E5 Developer Sandbox.**

Review:
[03 - Microsoft 365 Developer Program](03-m365-developer-program.md)

### My Legacy Sandbox Is Expiring

Microsoft is retiring legacy developer sandboxes.

A replacement sandbox cannot be created by
directly converting the legacy tenant.

Review:
[Legacy Sandbox Overview](../migration/legacy-sandbox-overview.md)

---

## 8. Still Having Problems?

Before requesting help, collect:

- Product or service involved
- Error message or error code
- Relevant timestamp
- Environment type
- Steps to reproduce the issue
- Actions already attempted

> [!WARNING]
> Never share passwords, access tokens, client secrets,
> payment information, or confidential tenant data
> in public GitHub issues.

### Where to Get Help

- [Microsoft Copilot Studio Community](https://community.powerplatform.com/forums/thread/?groupid=7d8c3e1a-9a5e-4e94-8e7e-3b8c8b6f2c21)
- [Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/)
- [Microsoft Power Platform Community](https://community.powerplatform.com/)
- [on questions?**

Continue to:

[09-faq.md](09-faq.md)

---

## Official Microsoft Resources

- [Get access to Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-licensing-subscriptions)
- [Copilot Studio licensing](https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing)
- [Copilot Studio environments](https://learn.microsoft.com/en-us/microsoft-copilot-studio/environments-first-run-experience)
- [SharePoint knowledge sources](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-sharepoint)
- [Power Platform environment creation](https://learn.microsoft.com/en-us/power-platform/admin/control-environment-creation)

---

**Previous:** [07-environment-validation.md](07-environment-validation.md) |
**Next:** [09-faq.md](09-faq.md) |
**Home:** [../README.md](../README.md)