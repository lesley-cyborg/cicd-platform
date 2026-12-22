# 0003 — One identity per environment, plus a separate read-only plan identity

- Status: Accepted
- Date: 2026-12

## Context

A single shared deployment identity, trusted by every environment, means any job that can
mint its token can reach dev, stage and prod resources and state. Pull-request plans are
worse: `terraform plan` evaluates provider and data-source logic, so a PR author can cause
code execution under whatever identity the plan job holds.

## Decision

Create **four** user-assigned managed identities in `rg-portal-ci-san`:

| Identity | Subject | Scope |
|---|---|---|
| `id-gha-portal-plan` | `…:pull_request` | `Reader` (subscription), `Storage Blob Data Reader` (state) |
| `id-gha-portal-dev` | `…:environment:dev` | `Contributor` + `RBAC Administrator` on `rg-portal-dev-san`; `Storage Blob Data Contributor` on `tfstate-dev` |
| `id-gha-portal-stage` | `…:environment:stage` | same pattern, own RG + container |
| `id-gha-portal-prod` | `…:environment:prod` | same pattern, own RG + container |

State is isolated in one container per environment. Resource groups are created by
`bootstrap-ci` and consumed by `envs/*` as **data sources**.

## Consequences

Positive:
- Blast radius contained to one environment; a compromised dev token cannot touch prod.
- Environment approval becomes a real control, because the write subject only exists post-approval.
- PR plans are read-only, so PR-time code execution cannot mutate infrastructure.
- `terraform destroy` of a workload cannot delete the resource group holding the pipeline's
  role assignments — role assignments die with their scope, so this ordering matters.
- Per-container state RBAC prevents one environment's identity reading another's state secrets.

Negative / accepted:
- More identities, credentials and role assignments to manage; `bootstrap-ci` is the single place they're defined.
- `RBAC Administrator` at RG scope is unconstrained (see threat model risk #1).
- Subscription-wide `Reader` exposes other environments' resource names (risk #2).
- The plan identity currently reads all three state containers (risk #5); to be narrowed.

## Alternatives considered

- **One shared identity across environments** — rejected: a single token reaches every environment.
- **Subscription-scope `Contributor`** — rejected: far wider than needed; RG scope is sufficient.
- **Branch-bound subject (`ref:refs/heads/main`)** — rejected: any workflow run on `main`, including one introduced by a merged PR, could mint the write token without passing an approval gate