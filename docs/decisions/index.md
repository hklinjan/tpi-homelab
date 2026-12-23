# Decisions

Architecture decision records: why things are the way they are. Never edited
after acceptance; a changed decision gets a new ADR that supersedes the old one.
New ADRs start from `0000-template.md`.

| #                                     | Decision                                                | Status   |
| ------------------------------------- | ------------------------------------------------------- | -------- |
| [0001](0001-k3s-single-server.md)     | k3s with 1 server and 3 workers                         | accepted |
| [0002](0002-ansible-for-nodes.md)     | Ansible for node setup and k3s install                  | accepted |
| [0003](0003-flux-helm-gitops.md)      | Flux and Helm for GitOps                                | accepted |
| [0004](0004-envoy-gateway.md)         | Envoy Gateway instead of ingress-nginx                  | accepted |
| [0005](0005-zensical-docs.md)         | Zensical documentation in the repo                      | accepted |
| [0006](0006-secrets-ansible-vault.md) | Ansible secrets in ansible-vault, password in 1Password | accepted |
| [0007](0007-ansible-via-uv.md)        | Ansible pinned as a uv dev dependency                   | accepted |
| [0008](0008-keep-flannel.md)          | Keep Flannel as the CNI                                 | accepted |
| [0009](0009-longhorn-storage.md)      | Longhorn as the only storage                            | accepted |
| [0010](0010-external-secrets-1password.md) | External Secrets Operator with 1Password           | accepted |
| [0011](0011-private-ca-lab-internal.md) | Private CA and lab.internal until there is a real domain | accepted |
| [0012](0012-grafana-observability-stack.md) | Prometheus, Loki, Tempo and Alloy, without Mimir | accepted |
| [0013](0013-single-replica-storage.md) | Single-replica Longhorn volumes for self-replicating or disposable data | accepted |
| [0014](0014-trivy-operator.md) | Trivy Operator for in-cluster security scanning | accepted |
