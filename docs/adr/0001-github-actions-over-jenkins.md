# 0001 — GitHub Actions over Jenkins / Azure DevOps

- Status: Accepted
- Date: 2026-12

## Context

A single engineer needs a CI/CD platform for Azure with zero running cost, native
workload identity federation (no stored cloud credentials), and reusable pipeline
logic shared across several repositories. The code and the portfolio already live on GitHub.

## Decision

Use **GitHub Actions**, with reusable workflows (`workflow_call`) hosted in a central
`cicd-platform` repository and consumed via pinned release tags.

## Consequences

Positive:
- No controller/agent to provision, patch, or expose. Jenkins would be one more attack surface.
- **Native OIDC** via `id-token: write` — removes stored Azure credentials entirely.
- Free minutes on public repositories; `ghcr.io` for artifacts.
- One fix in the centre propagates to every consumer on its next run.
- Environments provide approval gates whose OIDC subject is verifiable by Entra.

Negative / accepted:
- Vendor lock-in to GitHub's workflow syntax and OIDC issuer.
- Reusable workflows are discovered **only** directly in `.github/workflows/`; subfolders don't work, so files are grouped by name prefix.
- Hosted runners cannot reach private endpoints → data-plane operations need a self-hosted runner later.
- Public repos make plan/state artifacts unsafe to upload; apply must re-plan.
- Centralisation creates blast radius: mitigated by semver tags, pinned callers, branch protection, CODEOWNERS and a self-test workflow.

## Alternatives considered

- **Jenkins** — free software, but you run and patch the controller; plugin CVE history; credential storage; OIDC needs extra plugins. Rejected: operational burden and secret management.
- **Azure DevOps** — solid Azure integration and workload identity federation, but the code, PRs and portfolio are on GitHub; splitting them adds friction. Rejected for cohesion.
- **GitLab CI** — good OIDC support; rejected because reviewer visibility and the existing portfolio are on GitHub.