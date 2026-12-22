# 0004 — Keyless image signing (Sigstore Fulcio) over a stored cosign key

- Status: Accepted
- Date: 2026-12
- Supersedes: nothing. Related: 0002 (OIDC over client secrets)

## Context

Signing container images requires proving *who* produced an artifact. The conventional
cosign pattern generates a key pair and stores the private key in GitHub Secrets
(`COSIGN_PRIVATE_KEY`) plus a password (`COSIGN_PASSWORD`).

That is the same shape of problem as ADR 0002:

- The private key is **long-lived** and grants standing signing authority.
- Anyone who can run a workflow in the repo — or read the secret — can sign arbitrary
  images that pass verification.
- It must be rotated, and rotation invalidates or complicates verification of older
  artifacts.
- Revocation is manual and easy to get wrong.

We already removed long-lived Azure credentials by federating GitHub's OIDC identity.
Holding a long-lived signing key alongside that would be inconsistent.

## Decision

Use **keyless signing**. `cosign sign` with no key material, backed by:

1. GitHub Actions OIDC (`id-token: write`) minting a short-lived ID token.
2. **Fulcio** issuing a short-lived code-signing certificate (~10 minutes) whose Subject
   Alternative Name encodes the workflow identity.
3. **Rekor** recording the signature in a public, append-only transparency log.

Verification therefore checks *identity + issuer + log inclusion*, not possession of a
public key:

```bash
cosign verify IMAGE@DIGEST \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '<expected workflow identity>'
```

`--yes` suppresses the interactive prompt. `COSIGN_EXPERIMENTAL` is not required in
cosign v2 — keyless is the default when no key is supplied.

## Consequences

### Positive
- **No key material at rest.** Nothing in GitHub Secrets to steal or rotate.
- Signing authority is bound to a workflow identity, not to a bearer secret.
- Certificate lifetime is minutes, so a leaked certificate is near-useless.
- Rekor gives a public audit trail: anyone can see what was signed, when, by whom.
- Same trust primitive as Azure access (ADR 0002) — one mental model, two targets.

### Negative / accepted
- **Requires `id-token: write`, granted by the caller.** A reusable workflow cannot
  elevate above the caller's ceiling. Removing it from the caller breaks signing — which
  is correct fail-closed behaviour, and is break-test 2.
- **Verifiers must know the expected identity.** A signature alone is not authorisation;
  `cosign verify` without `--certificate-identity*` proves only "someone in Sigstore signed
  this". Policy must pin the identity.
- **With reusable workflows the identity is the CALLED workflow**, not the caller. The
  certificate encodes `job_workflow_ref`, i.e.
  `https://github.com/lesley-cyborg/cicd-platform/.github/workflows/container-release.yml@refs/tags/<tag>`.
  Pinning the caller's path in policy will fail verification. This is the two-hop supply
  chain from ADR 0001 appearing in a certificate.
- **External dependency at signing time.** Fulcio and Rekor must be reachable. If they
  are down, release fails. Accepted: failing closed beats publishing unsigned.
- **Verification depends on log inclusion, not certificate expiry.** An expired
  certificate still verifies because Rekor proves it was valid when used. Verifiers must
  not reject on expiry alone.
- The transparency log is **public**. Image names and workflow identities are visible to
  anyone. Acceptable for a public repo; a private product would need a private Rekor or a
  different trust root.

## Alternatives considered

| Option | Why rejected |
|---|---|
| cosign key pair in GitHub Secrets | Long-lived standing authority; rotation and revocation burden; the exact class of risk ADR 0002 removed |
| KMS-backed key (Azure Key Vault) | Better than a raw secret — key never leaves the HSM — but still a long-lived key, needs Azure reachability and RBAC at sign time, and costs money. Revisit for regulated workloads |
| Notation / Notary v2 | Viable, comparable guarantees, different ecosystem and verifier tooling. Rejected for toolchain cohesion with Trivy/Sigstore |
| No signing | Leaves "who built this?" unanswerable and registry-write equal to code-execution in prod |

## Verification status

- Design implemented in `container-release.yml`.
- PENDING: first successful keyless signature and observed certificate identity.
- PENDING: break-test 2 (remove `id-token: write` from caller → signing fails).