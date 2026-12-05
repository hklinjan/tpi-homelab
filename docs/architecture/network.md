# Network

All nodes sit on the home LAN (`192.168.0.0/24`). There is no ingress yet:
web UIs are reached with `kubectl port-forward`. Envoy Gateway on ports 80 and
443 is **planned** (dashed below).

```mermaid
flowchart LR
  client["Browser on LAN"] -. "80 / 443 (planned)" .-> gw["Envoy Gateway (planned)<br/>(ServiceLB on node IPs)"]
  gw -. "HTTPRoute" .-> svc["App Service"]
  laptop["Laptop (WSL)"] -- "22 SSH" --> nodes["tpi-node-1–4"]
  laptop -- "6443 kube API" --> srv["tpi-node-2 server"]
  workers["tpi-node-1, 3, 4 agents"] -- "6443 join / API" --> srv
```

## Addresses

Verify the IP per name against `inventory/hosts.yml`.

| Host       | IP            | Role                     |
| ---------- | ------------- | ------------------------ |
| tpi-node-1 | 192.168.0.110 | worker                   |
| tpi-node-2 | 192.168.0.188 | k3s server, API endpoint |
| tpi-node-3 | 192.168.0.180 | worker                   |
| tpi-node-4 | 192.168.0.131 | worker                   |

!!! warning "IPs are DHCP leases"
Set DHCP reservations in the router so they never change. Workers join the
cluster through tpi-node-2's IP, and the inventory depends on all four.

## Ports

| Port        | Where               | Used for                                  |
| ----------- | ------------------- | ----------------------------------------- |
| 22/tcp      | all nodes           | SSH, Ansible                              |
| 6443/tcp    | tpi-node-2          | Kubernetes API (kubectl, workers joining) |
| 10250/tcp   | all nodes           | kubelet                                   |
| 8472/udp    | all nodes           | Flannel VXLAN (pod network)               |
| 80, 443/tcp | nodes via ServiceLB | Envoy Gateway ingress (planned)           |

## Ingress (planned)

!!! info "Planned – not deployed yet"
    Nothing below exists in the cluster or the repo yet; see
    [ADR 0004](../decisions/0004-envoy-gateway.md). Today only Traefik being
    disabled is real.

- **Gateway API** via Envoy Gateway: one shared `Gateway` in `envoy-gateway-system`,
  one `HTTPRoute` per app.
- **Load balancer:** k3s ServiceLB exposes the Envoy proxy on the node IPs.
  Later option: MetalLB with a dedicated VIP (`--disable servicelb`).
- **Traefik** (k3s default) is disabled.

## DNS and TLS

!!! todo "Decide"
Local domain name (e.g. `*.home.<domain>`), where DNS records live, and the
cert-manager solver (DNS-01 needed for a wildcard certificate).
