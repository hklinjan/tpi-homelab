# 09 – Envoy Gateway and cert-manager

**Goal:** web UIs are reached at `https://<app>.lab.internal` through one shared
Gateway, with certificates from cert-manager, instead of `kubectl port-forward`.

Why Envoy Gateway: [ADR 0004](../decisions/0004-envoy-gateway.md).
Why a private CA and `lab.internal`: [ADR 0011](../decisions/0011-private-ca-lab-internal.md).

```mermaid
flowchart LR
  browser["Browser (LAN)"] -- "https://grafana.lab.internal" --> lb["ServiceLB<br/>node IPs :80 / :443"]
  subgraph cluster["k3s cluster"]
    lb --> envoy["Envoy proxy pod<br/>(Gateway homelab)"]
    envoy -- "HTTPRoute" --> svc["Service grafana"]
    eg["Envoy Gateway controller"] -. "configures" .-> envoy
    cm["cert-manager"] -- "wildcard cert<br/>*.lab.internal" --> envoy
    ca["ClusterIssuer homelab-ca"] --> cm
  end
```

## 1. Who installs what

| Piece | Installed by | Where |
| --- | --- | --- |
| Gateway API CRDs (`Gateway`, `HTTPRoute`, …) | **k3s** (HelmChart `kube-system/gateway-api-crd`) | not in this repo |
| Envoy Gateway CRDs (`EnvoyProxy`, policies) | Flux Kustomization `infra-crds` (plain YAML from the chart artifact) | `clusters/homelab/infrastructure.yml` |
| Envoy Gateway controller | HelmRelease `envoy-gateway` | `infrastructure/controllers/envoy-gateway/` |
| cert-manager (+ its CRDs) | HelmRelease `cert-manager` | `infrastructure/controllers/cert-manager/` |
| CA, issuers | Flux `infra-configs` | `infrastructure/configs/cert-manager/` |
| EnvoyProxy, GatewayClass, Gateway, HTTPS redirect | Flux `infra-configs` | `infrastructure/configs/gateway/` |
| One `HTTPRoute` per app | Flux `apps` | `apps/base/<app>/httproute.yaml` |

k3s already ships the Gateway API CRDs. The Envoy Gateway chart bundles its own
(older, experimental channel) copy, so the chart runs with `crds.enabled: false`
and k3s stays the single owner.

Envoy's own CRDs are **not** a HelmRelease: Helm stores the whole chart in a
release Secret, and Envoy's CRD chart is over the 1 MiB Secret limit
(`Secret "sh.helm.release.v1.…" is invalid: data: Too long`). Instead, an
`OCIRepository` extracts the `gateway-helm` chart and the `infra-crds`
Kustomization applies the plain files in `gateway-helm/charts/crds/crds/generated`
with server-side apply. `prune: false`, because deleting a CRD deletes every
object of that kind.

!!! note "Upgrading Envoy Gateway"
    Bump the tag in **both** OCIRepositories: `envoy-gateway-crds`
    (`clusters/homelab/infrastructure.yml`) and `envoy-gateway`
    (`infrastructure/controllers/envoy-gateway/repository.yaml`).

Flux order: `infra-crds` → `infra-controllers` → `infra-configs` → `apps`.

## 2. Controllers (infra-controllers)

```text
infrastructure/controllers/envoy-gateway/
  namespace.yaml        # envoy-gateway-system
  repository.yaml       # OCIRepository gateway-helm (1.10.0)
  release.yaml          # controller, crds.enabled: false
infrastructure/controllers/cert-manager/
  namespace.yaml        # cert-manager
  repository.yaml       # HelmRepository https://charts.jetstack.io
  release.yaml          # v1.21.3, crds.enabled, gatewayAPI.enabled
```

Envoy publishes its charts only as OCI artifacts, so they use `OCIRepository` +
`chartRef` instead of `HelmRepository` + `chart.spec`.

All controllers run on tpi-node-2 (nodeSelector + toleration), like ESO. The Envoy
**proxy** pods, which carry the traffic, run on the workers.

## 3. CA and issuers (infra-configs)

```text
selfsigned (ClusterIssuer)
  └─ homelab-ca (Certificate, isCA, 10 years) → Secret cert-manager/homelab-ca
       └─ homelab-ca (ClusterIssuer) signs everything else
```

## 4. The Gateway (infra-configs)

| Object | What it does |
| --- | --- |
| `EnvoyProxy homelab` | proxy pod size; Service type `LoadBalancer` → ServiceLB on every node IP; `externalTrafficPolicy: Cluster` so any node IP works |
| `GatewayClass envoy` | "Gateways of this class are run by Envoy Gateway, with EnvoyProxy `homelab`" |
| `Gateway homelab` | listener `http` :80 and `https` :443 for `*.lab.internal`; annotation `cert-manager.io/cluster-issuer: homelab-ca` |
| `HTTPRoute https-redirect` | everything on `http` → 301 to `https` |

cert-manager sees the annotation and creates a Certificate for the `https`
listener (`*.lab.internal` → Secret `wildcard-lab-internal-tls`), which the
listener references.

## 5. Exposing an app

```yaml
# infrastructure/monitoring/grafana/httproute.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: grafana
  namespace: monitoring
spec:
  parentRefs:
    - name: homelab
      namespace: envoy-gateway-system
      sectionName: https
  hostnames:
    - grafana.lab.internal
  rules:
    - backendRefs:
        - name: grafana
          port: 80
```

## 6. Client setup (once per machine)

**Name resolution.** No DNS server knows `lab.internal`; add entries to the hosts
file (any node IP works). On Windows, as administrator, edit
`C:\Windows\System32\drivers\etc\hosts`:

```text
192.168.0.110  grafana.lab.internal radar.lab.internal
```

Router DNS with a wildcard `*.lab.internal` entry is the nicer option if the
router supports it.

**Trust the CA.** Export the CA certificate:

```bash
kubectl -n cert-manager get secret homelab-ca -o jsonpath='{.data.ca\.crt}' | base64 -d > homelab-ca.crt
```

Import it on Windows (current user, no admin needed). Edge and Chrome then trust it:

```powershell
certutil -user -addstore Root homelab-ca.crt
```

Firefox has its own store: Settings → Privacy & Security → Certificates → Import.

!!! warning
    A rebuilt cluster creates a new CA. Export and import it again.

## Checkpoint

```bash
flux get ks                                      # infra-crds … apps Ready
flux get hr -A                                   # cert-manager, envoy-gateway Ready
kubectl get clusterissuer                        # selfsigned, homelab-ca  READY True
kubectl get gateway -n envoy-gateway-system      # homelab  PROGRAMMED True, ADDRESS = node IPs
kubectl get certificate -A                       # homelab-ca, wildcard-lab-internal-tls  READY True
kubectl get httproute -A                         # https-redirect, grafana, radar
curl -I http://grafana.lab.internal              # 301 → https
curl --cacert homelab-ca.crt https://grafana.lab.internal    # Grafana login page
```

## Useful commands

```bash
kubectl describe gateway homelab -n envoy-gateway-system     # listener status, attached routes
kubectl describe httproute <name> -n <ns>                     # Accepted / ResolvedRefs conditions
kubectl -n envoy-gateway-system logs deploy/envoy-gateway --tail=50
kubectl describe certificate <name> -n <ns>                   # issuance events
kubectl -n cert-manager logs deploy/cert-manager --tail=50
```

## Later: a real domain

1. Buy a domain on Cloudflare; Cloudflare API token into 1Password → ExternalSecret.
2. Add an ACME ClusterIssuer (Let's Encrypt, DNS-01 Cloudflare), staging first.
3. Change the Gateway annotation to that issuer and the hostnames to
   `*.home.<domain>`; update each HTTPRoute.
