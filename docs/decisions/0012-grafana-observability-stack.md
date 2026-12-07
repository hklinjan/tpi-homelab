# 0012 Prometheus, Loki, Tempo and Alloy for observability, without Mimir

Date: 2026-12-07 · Status: accepted

## Context
The cluster has no metrics, logs or traces beyond `kubectl logs` and `kubectl top`.
The next projects (NATS JetStream, .NET services with sagas and an outbox) need
distributed tracing across services and per-stream metrics to be understood at
all. Everything has to run on arm64 and on three workers with 32, 8 and 8 GB of
RAM, next to Longhorn and the apps.

Options considered:

- **Full Grafana LGTM** (Loki, Grafana, Tempo, Mimir): the common reference
  stack, but Mimir is built for horizontal scale and object storage, and needs
  several GB of RAM for a few thousand series
- **kube-prometheus-stack + Loki + Tempo + Alloy**: the same Grafana experience,
  with a single Prometheus for metrics
- **SigNoz**: one product for all three signals, but runs ClickHouse (heavy)
- **Jaeger v2**: light, but traces only

## Decision
Run the Grafana stack without Mimir, all installed by Flux in the `monitoring`
namespace:

- **kube-prometheus-stack** for Prometheus, Alertmanager, Grafana,
  node-exporter and kube-state-metrics. One Prometheus with local storage.
  The prometheus-operator CRDs come from their own release
  (`prometheus-operator-crds`) in `infra-controllers`, so any app can ship a
  ServiceMonitor without waiting for the monitoring stack.
- **Loki** in `SingleBinary` mode with filesystem storage.
- **Tempo** in monolithic mode with local storage and the metrics generator
  (service graph, span metrics) writing to Prometheus.
- **Grafana Alloy** as a DaemonSet: tails pod logs on each node and receives
  OTLP from apps (`alloy.monitoring.svc:4317`), forwarding to Tempo, Loki and
  Prometheus.
- **Grafana is stateless**: no volume; datasources and dashboards are
  provisioned from Git. Admin login from 1Password through External Secrets.

No object storage for now; Loki and Tempo can move to S3-compatible storage
(for example Garage) later without changing the apps.

## Consequences
+ Metrics, logs and traces linked in one Grafana: exemplar → trace,
  trace → logs, log line → trace
+ About 2 GB of RAM requested in total, most of it on tpi-node-1
+ The same tools and query languages (PromQL, LogQL, TraceQL) used at work
+ Apps only know one endpoint (OTLP to Alloy); backends can change behind it
- Four Helm charts from two Grafana repos to keep up to date
  (the Tempo chart moved to `grafana-community` in 2026)
- Single replicas everywhere: no HA for monitoring. If tpi-node-1 is down,
  so are metrics, logs and traces (see [ADR 0013](0013-single-replica-storage.md))
- Prometheus local storage caps retention (15 days / 15 GB); long-term metrics
  would need Mimir or Thanos after all
- Dashboards edited in the Grafana UI are lost on restart; they must be
  exported to Git
- k3s embeds the controller-manager, scheduler and proxy, so those
  kube-prometheus-stack targets and alerts are disabled
