# 0010 External Secrets Operator with 1Password for cluster secrets

Date: 2026-12-05 · Status: accepted

## Context
Apps deployed by Flux need secrets (API tokens and similar). They must not be
in Git in plain text. [ADR 0003](0003-flux-helm-gitops.md) left this open:
"SOPS + age or an external secrets operator". 1Password already holds the
Ansible vault password ([ADR 0006](0006-secrets-ansible-vault.md)).

## Decision
Run External Secrets Operator (pinned chart, via Flux) with one
`ClusterSecretStore` named `onepassword`, using the 1Password SDK provider and
a service account restricted to the `homelab` vault. Each app commits an
`ExternalSecret` that names 1Password fields; ESO creates the Kubernetes Secret.
The service account token is the one secret created by hand in the cluster.

## Consequences
+ No secret values in Git, encrypted or not; nothing to re-encrypt or rotate in the repo
+ One place to see and change every secret: 1Password
+ Changing a value needs no commit; it syncs within `refreshInterval`
- Depends on 1Password being reachable; synced Secrets keep working if it isn't,
  but new or changed ones don't sync
- One manual bootstrap step per cluster (the token secret) – see the
  [runbook](../runbooks/onepassword-token.md)
- The service account token can read the whole `homelab` vault
- Generated Secrets are plain Kubernetes Secrets in etcd (not encrypted at rest)
