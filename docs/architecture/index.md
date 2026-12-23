# Architecture

A 4-node k3s cluster on a Turing Pi 2: Ansible builds the nodes, Flux deploys
everything inside the cluster from Git.

```mermaid
flowchart LR
  laptop["Laptop (WSL)<br/>Ansible · kubectl · flux"]
  git[("Git repo<br/>tpi-homelab")]
  subgraph cluster["k3s cluster"]
    flux["Flux"]
    infra["Infrastructure<br/>Longhorn · External Secrets<br/>Envoy Gateway · cert-manager<br/>monitoring · Trivy"]
    apps["Apps"]
    flux --> infra --> apps
  end
  nodes["tpi-node-2 server<br/>tpi-node-1, 3, 4 workers"]

  laptop -- "git push" --> git
  git -- "pulls" --> flux
  laptop -- "Ansible over SSH" --> nodes
  cluster -. "runs on" .- nodes
```

## Layers

| Layer              | Tool                        | Owns                                | Details                      |
| ------------------ | --------------------------- | ----------------------------------- | ---------------------------- |
| Hardware           | Turing Pi 2 + RK1           | boards, storage, BMC                | [Hardware](hardware.md)      |
| Network            | router, DHCP; Envoy Gateway | IPs, ports, ingress     | [Network](network.md)  |
| Machines & k3s     | Ansible                     | OS prep, k3s install, joining nodes | [Guides](../guides/index.md) |
| Inside the cluster | Flux + Helm                 | infrastructure and apps             | [GitOps](gitops.md)          |

## Principles

- **Nodes are rebuildable:** a failed node is reflashed and rejoined with one Ansible run.
- **Git is the source of truth:** no manual `kubectl apply` or `helm install`.
- **Secrets never in plain text:** ansible-vault for Ansible, 1Password via
  External Secrets for the cluster ([ADR 0010](../decisions/0010-external-secrets-1password.md)).
- **Workloads on the workers:** the server is tainted `NoSchedule`; only
  node-level agents tolerate it (Longhorn, External Secrets, Alloy,
  node-exporter, Trivy's node checks).
- **Scanned continuously:** Trivy Operator rescans every running image and
  manifest daily ([ADR 0014](../decisions/0014-trivy-operator.md)).

Why each choice was made: [Decisions](../decisions/index.md).
