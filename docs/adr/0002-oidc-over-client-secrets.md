# 0002 — OIDC workload identity federation over client secrets

- Status: Accepted
- Date: 2026-12

## Context

The conventional pattern stores an Entra service principal **client secret** in GitHub
secrets. That secret is long-lived, grants standing access to the subscription, must be
rotated, and is exfiltratable by anyone who can run a workflow or read the secret.
The tenant may also deny app-registration creation to non-admins.

## Decision

Use **OIDC federation on user-assigned managed identities**. GitHub mints a short-lived
ID token; Entra exchanges it for an access token only if the token's issuer, audience and
**subject** match a federated credential. Terraform authenticates via `ARM_USE_OIDC=true`
plus `ARM_CLIENT_ID` / `ARM_TENANT_ID` / `ARM_SUBSCRIPTION_ID` — no `azure/login` step and
no stored credential.

Subjects are bound to intent:
- `repo:…:pull_request` → read-only plan identity
- `repo:…:environment:<env>` → write identity, issued only after environment approval

## Consequences

Positive:
- **Nothing to leak or rotate.** Tokens are short-lived and audience-bound.
- The approval gate is enforced by Entra, not by workflow YAML.
- Managed identities need no Entra directory permissions, unlike app registrations.
- Failure modes are explicit and diagnosable (`AADSTS700213` names the presented subject).

Negative / accepted:
- Subject strings must match exactly, including GitHub's immutable owner-ID/repo-ID form.
  A repo rename/transfer or a subject-format change breaks auth **closed** — which is the
  desired direction, but requires a deliberate credential update.
- Environment-scoped subjects require the job to declare `environment:`, and the
  environment to exist **with protection rules**; a missing environment is auto-created unprotected.
- IDs are configuration, not secrets: stored as repository **variables**. Variables created
  at environment scope are invisible to jobs without an environment — a real failure we hit.

## Alternatives considered

- **SP client secret** — rejected: standing credential, rotation burden, high blast radius.
- **SP certificate** — better than a secret, but still long-lived key material to store and rotate.
- **Federated credential on an app registration** — equivalent security, but requires directory
  permissions that restricted tenants deny. Managed identity avoids that dependency.