# Environment Readiness Checklist

Use this technical checklist to validate the approved setup. Do not run tests, create resources, or enable billing without the appropriate authorization.

## Identity and tenant

- [ ] Sign in with the intended work or school account and verify the tenant.
- [ ] Confirm the tenant is appropriate for development and that its policies permit your intended work.
- [ ] If using a developer sandbox, check eligibility, current expiration, and any legacy status.

## Environment and access

- [ ] Select the approved Power Platform environment and confirm its name.
- [ ] Verify environment access, required maker permissions, and any security group membership.
- [ ] Confirm the environment type, region, Dataverse needs, and relevant governance settings with an administrator.
- [ ] Verify Copilot Studio access and the exact capabilities required by the intended agent type.
- [ ] Confirm the trial or license status and any applicable, approved consumption billing.

## Functional validation

- [ ] Open Copilot Studio in a supported browser.
- [ ] Open an approved test agent or create a disposable test agent only if authorized.
- [ ] Send a non-sensitive test message in the relevant test or preview experience and verify that a response appears without an access or configuration error.
- [ ] Record any failed step and sanitized error; contact the appropriate administrator or support contact if needed.
- [ ] Clean up disposable resources according to applicable instructions and policies.

See [environment validation](../docs/07-environment-validation.md) and [troubleshooting](../docs/08-troubleshooting.md).
