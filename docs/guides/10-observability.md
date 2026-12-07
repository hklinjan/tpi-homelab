# 10 – Observability: metrics, logs and traces

**Goal:** one Grafana at `https://grafana.lab.internal` with metrics (Prometheus),
logs (Loki) and traces (Tempo) from the whole cluster, linked to each other.
Apps send OpenTelemetry (OTLP) to one endpoint: `alloy.monitoring.svc:4317`.

Why this stack and not full LGTM with Mimir: [ADR 0012](../decisions/0012-grafana-observability-stack.md).
Why single-replica volumes: [ADR 0013](../decisions/0013-single-replica-storage.md).

```mermaid
flowchart LR
  subgraph nodes["every node"]
    alloy["Alloy (DaemonSet)"]
    ne["node-exporter"]
    files["/var/log/pods"] --> alloy
  end
  apps[".NET / other apps"] -- "OTLP :4317 / :4318" --> alloy
  alloy -- "traces (OTLP)" --> tempo["Tempo"]
  alloy -- "pod logs, OTLP logs" --> loki["Loki"]
  alloy -- "OTLP metrics" --> prom["Prometheus"]
  tempo -- "service graph,<br/>span metrics" --> prom
  prom -- "scrapes ServiceMonitors,<br/>PodMonitors" --> ne
  grafana["Grafana"] --> prom & loki & tempo
  browser["Browser"] -- "https://grafana.lab.internal" --> grafana
```

## 1. Who installs what

| Piece | Installed by | Where |
| --- | --- | --- |
| prometheus-operator CRDs (`ServiceMonitor`, `PodMonitor`, …) | HelmRelease `prometheus-operator-crds` (in `flux-system`) | `infrastructure/controllers/prometheus-operator-crds/` |
| Prometheus, Alertmanager, Grafana, node-exporter, kube-state-metrics | HelmRelease `kube-prometheus-stack` 94.5.0 | `infrastructure/monitoring/kube-prometheus-stack/` |
| Loki 3.6 | HelmRelease `loki` 7.7.0 | `infrastructure/monitoring/loki/` |
| Tempo 3.1 | HelmRelease `tempo` 3.2.1 (`grafana-community` repo) | `infrastructure/monitoring/tempo/` |
| Alloy | HelmRelease `alloy` 1.16.0 + ConfigMap from `config.alloy` | `infrastructure/monitoring/alloy/` |
| Grafana admin login | ExternalSecret `grafana-admin` (1Password) | `infrastructure/monitoring/grafana-admin.externalsecret.yaml` |
| `grafana.lab.internal` | HTTPRoute `grafana` | `infrastructure/monitoring/grafana/httproute.yaml` |
| NATS metrics | `promExporter` sidecar + PodMonitor in the NATS chart | `apps/base/nats/release.yaml` |

Flux order: `infra-crds` → `infra-controllers` → `infra-configs` → `infra-monitoring`.
`apps` depends on `infra-configs` only; it does not wait for monitoring.

`infra-monitoring` is its own Flux Kustomization because Grafana needs the
`onepassword` ClusterSecretStore and the Gateway, both from `infra-configs`.
Inside `infra-controllers` it would wait for something that is only created
after controllers are Ready.

The operator CRDs are a separate, small release (not `crds.enabled` in
kube-prometheus-stack) so that:

- kube-prometheus-stack's Helm release Secret stays far below the 1 MiB limit
  that Envoy's CRDs ran into ([guide 09](09-envoy-gateway.md#1-who-installs-what))
- apps can ship a PodMonitor as soon as `infra-controllers` is Ready

The CRDs carry `helm.sh/resource-policy: keep`: deleting a CRD deletes every
object of that kind.

## 2. Where things run and what they store

| Pod | Node | Volume | Retention | Memory request / limit |
| --- | --- | --- | --- | --- |
| Prometheus (`kps-prometheus`) | tpi-node-1 (preferred) | 20Gi `longhorn-single` | 15 days or 15 GB | 1Gi / 2Gi |
| Loki | tpi-node-1 (preferred) | 20Gi `longhorn-single` | 7 days | 256Mi / 1Gi |
| Tempo | tpi-node-1 (preferred) | 10Gi `longhorn-single` | 72 hours | 256Mi / 1Gi |
| Alertmanager | any worker | 1Gi `longhorn` | – | 32Mi / 128Mi |
| Grafana | any worker | none | – | 128Mi / 512Mi |
| Alloy | all 4 nodes | none | – | 64Mi / 256Mi each |
| node-exporter | all 4 nodes | none | – | small |

The three stores prefer tpi-node-1, the 32 GB worker, so the 8 GB workers keep
room for NATS and apps. With `strict-local` volumes the pod then stays on that
node: if tpi-node-1 is down, monitoring is down ([ADR 0013](../decisions/0013-single-replica-storage.md)).

## 3. kube-prometheus-stack

Settings that matter on this cluster:

| Setting | Why |
| --- | --- |
| `fullnameOverride: kps` | short names: `kps-prometheus`, `kps-alertmanager` |
| `crds.enabled: false` | CRDs come from `prometheus-operator-crds` |
| `kubeControllerManager`, `kubeScheduler`, `kubeProxy`, `kubeEtcd`: `enabled: false` | k3s runs them inside the k3s binary: no pods, so the targets would always be down and their alerts always firing |
| `*SelectorNilUsesHelmValues: false` | Prometheus picks up ServiceMonitors, PodMonitors and rules from every chart, not only those labelled `release: kube-prometheus-stack` |
| `enableRemoteWriteReceiver`, `enableOTLPReceiver` | Tempo writes span metrics, Alloy writes OTLP metrics |
| `enableFeatures: [exemplar-storage]` | exemplars link a point on a graph to the trace behind it |
| `grafana.fullnameOverride: grafana` | Service `grafana` on port 80, used by the HTTPRoute |

Grafana is a **subchart** of kube-prometheus-stack: its settings are the
`grafana:` block in that HelmRelease. It has no volume. The Prometheus
datasource comes from the chart; Loki and Tempo are in `additionalDataSources`.

## 4. Loki

`deploymentMode: SingleBinary` with `storage.type: filesystem`. The chart's
default, `SimpleScalable`, needs object storage.

Turned off on purpose:

| Value | Why |
| --- | --- |
| `backend`, `read`, `write`: `replicas: 0` | SimpleScalable components |
| `chunksCache.enabled: false` | memcached that **requests 8 GB of RAM** by default |
| `resultsCache.enabled: false` | another memcached |
| `gateway.enabled: false` | nginx in front of Loki; clients use `loki:3100` directly |
| `lokiCanary`, `test` | synthetic log generator and Helm test pod |

`allow_structured_metadata: true` lets OTLP logs keep `trace_id` as
metadata, which the Loki datasource turns into a link to Tempo.

## 5. Tempo

Monolithic chart from the `grafana-community` repo: the charts in the `grafana`
repo were deprecated in January 2026. Tempo 3.x replaced the ingester with a
**live-store** and the compactor with a **backend scheduler/worker**; in
monolithic mode they all run in the one pod.

- Receivers: OTLP only (the Jaeger receivers are removed)
- Metrics generator: `service-graphs` and `span-metrics` processors, remote
  write to `kps-prometheus:9090/api/v1/write`. This draws the service map in
  Grafana and gives request rate, errors and duration per service and span.

## 6. Alloy

A DaemonSet (with the control-plane toleration, so tpi-node-2's logs are
included). The pipeline lives in its own file, `alloy/config.alloy`, which
Kustomize turns into ConfigMap `alloy-config`:

```text
/var/log/pods (this node only) → loki.source.file → stage.cri → Loki push API
OTLP :4317 / :4318 → batch → traces  → Tempo (OTLP gRPC)
                           → logs    → Loki (/otlp)
                           → metrics → Prometheus (/api/v1/otlp)
```

Pod logs get the labels `namespace`, `pod`, `container`, `node` and `app`.

The ConfigMap has no hash suffix (`disableNameSuffixHash: true`) because the
HelmRelease refers to it by name. A change still takes effect: the chart's
config-reloader sidecar sees the new file and reloads Alloy without a restart.
An invalid config is rejected and Alloy keeps the last good one, so format and
check it before pushing:

```bash
docker run --rm -v "$PWD/infrastructure/monitoring/alloy:/work" -w /work \
  --user "$(id -u):$(id -g)" grafana/alloy:v1.22.0 fmt -w config.alloy
```

## 7. Grafana: login and links

**Admin login.** Create the 1Password item once:

```bash
op item create --vault homelab --category login --title grafana-admin \
  username=admin --generate-password
```

ExternalSecret `grafana-admin` maps its `username` and `password` fields to the
`admin-user` and `admin-password` keys Grafana expects.

**Linked datasources:**

| From | To | How |
| --- | --- | --- |
| Prometheus exemplar | Tempo trace | `exemplarTraceIdDestinations` (label `trace_id`) |
| Tempo span | Loki logs | `tracesToLogsV2`, ±5 minutes around the span, filtered by trace ID |
| Tempo | Prometheus | `tracesToMetrics`, `serviceMap` |
| Loki log line | Tempo trace | derived field on the `trace_id` label |

In provisioning files `$` must be written as `$$`, otherwise Grafana treats
`${__value.raw}` as an environment variable.

**Client setup.** Add `grafana.lab.internal` to the hosts file next to the
other names ([guide 09](09-envoy-gateway.md#6-client-setup-once-per-machine)).
The wildcard certificate already covers it.

## 8. Sending telemetry from an app

Point the OpenTelemetry SDK at Alloy:

```yaml
env:
  - name: OTEL_EXPORTER_OTLP_ENDPOINT
    value: http://alloy.monitoring.svc:4317
  - name: OTEL_SERVICE_NAME
    value: my-service
```

To expose an app's own `/metrics` endpoint instead, add a `ServiceMonitor` or
`PodMonitor` next to it in `apps/base/<app>/`; no label is needed.

## Checkpoint

```bash
flux get ks                                        # … infra-configs, infra-monitoring, apps Ready
flux get hr -n flux-system prometheus-operator-crds
flux get hr -n monitoring                          # kube-prometheus-stack, loki, tempo, alloy Ready
kubectl -n monitoring get pods -o wide             # prometheus, loki, tempo on tpi-node-1; alloy on all 4
kubectl -n monitoring get pvc                      # 3 × longhorn-single, 1 × longhorn, all Bound
kubectl -n monitoring get externalsecret           # grafana-admin  SecretSynced
kubectl -n monitoring get httproute                # grafana
curl --cacert homelab-ca.crt -I https://grafana.lab.internal/login   # 200
```

In Grafana:

- [ ] Log in with the 1Password credentials
- [ ] Dashboards → Kubernetes / Compute Resources / Cluster shows all 4 nodes
- [ ] Alerting → only `Watchdog` firing
- [ ] Prometheus targets all UP:
      `kubectl -n monitoring port-forward svc/kps-prometheus 9090`, open `/targets`
- [ ] Explore → Loki: `{namespace="nats"}` shows NATS logs from all 3 servers
- [ ] A test trace arrives in Tempo (below) and the service graph shows it

Send a test trace with OpenTelemetry's `telemetrygen`:

```bash
kubectl -n monitoring run telemetrygen --rm -it --restart=Never \
  --image=ghcr.io/open-telemetry/opentelemetry-collector-contrib/telemetrygen:latest -- \
  traces --otlp-endpoint=alloy.monitoring.svc:4317 --otlp-insecure --traces 5 --service checkpoint
```

Then Explore → Tempo → Search, service name `checkpoint`.

## Useful commands

```bash
kubectl -n monitoring logs ds/alloy -c alloy --tail=50         # pipeline errors, rejected config
kubectl -n monitoring port-forward ds/alloy 12345               # Alloy UI: component graph and health
kubectl -n monitoring logs tempo-0 --tail=50
kubectl -n monitoring logs loki-0 -c loki --tail=50
kubectl -n monitoring port-forward svc/kps-prometheus 9090      # targets, rules, TSDB status
kubectl -n monitoring port-forward svc/kps-alertmanager 9093
kubectl get servicemonitor,podmonitor -A
```

## Later

1. Alertmanager receiver (ntfy or email); silence alerts that don't apply to k3s.
2. ServiceMonitors for Longhorn, cert-manager, Envoy Gateway and Flux.
3. Dashboards as ConfigMaps in Git (label `grafana_dashboard: "1"`), starting
   with NATS JetStream.
4. Object storage (Garage) for Loki and Tempo, then longer retention.
5. Scrape the k3s-embedded control plane (`--kube-*-arg=bind-address=0.0.0.0`
   in `extra_server_args`).

## What I learned

_To fill in after the stack is running._
