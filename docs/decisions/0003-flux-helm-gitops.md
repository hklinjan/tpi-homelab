# 0003 Flux and Helm for GitOps

Date: 2026-12-02 · Status: accepted

## Context
Want everything inside the cluster reproducible from Git, with no manual
`kubectl apply` or `helm install`, so a rebuilt cluster restores itself.

## Decision
Bootstrap Flux once, pointing at `clusters/homelab`. Install software as
HelmReleases; chart values live in Git. Flux Kustomizations apply in order:
infra-controllers → infra-configs → apps.

## Consequences
+ Git is the single source of truth; changes are reviewable commits
+ A rebuilt cluster reconverges from the repo after `flux bootstrap`
+ Helm charts without running Helm by hand
- Every change goes through a commit, even quick experiments
- Secrets need SOPS + age (or an external secrets operator) before going into Git
