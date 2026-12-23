# 11 – Security scanning with Trivy Operator

**Goal:** every image and manifest in the cluster is scanned continuously, the
results live next to the workloads as Kubernetes objects, and Prometheus has
the counts. New CVEs show up for images that haven't changed.

Why Trivy Operator and not Kubescape or a CI-only scan: [ADR 0014](../decisions/0014-trivy-operator.md).

```mermaid
flowchart LR
  op["trivy-operator"] -- "watches" --> wl["Pods, ReplicaSets,<br/>DaemonSets, Roles, …"]
  op -- "starts" --> jobs["scan jobs<br/>(2 at a time)"]
  op -- "starts, one node at a time" --> nc["node-collector<br/>(per node)"]
  jobs -- "image layers" --> reg["registries<br/>(ghcr.io, docker.io, …)"]
  jobs -- "vulnerability lookups" --> srv["trivy-server<br/>CVE database on a PVC"]
  srv -- "daily update" --> db["mirror.gcr.io/aquasec/trivy-db"]
  op -- "writes" --> rep["reports<br/>(CRDs, next to each workload)"]
  prom["Prometheus"] -- "scrapes ServiceMonitor" --> op
```

## 1. Who installs what

| Piece                                                       | Installed by                                                           | Where                                        |
| ----------------------------------------------------------- | ---------------------------------------------------------------------- | -------------------------------------------- |
| Trivy Operator 0.37 with Trivy 0.77                         | HelmRelease `trivy-operator` 0.39.0 (`aqua` repo)                      | `infrastructure/controllers/trivy-operator/` |
| Report CRDs (`VulnerabilityReport`, `ConfigAuditReport`, …) | the same chart (`crds/`), `crds: CreateReplace` on install and upgrade | –                                            |
| ServiceMonitor                                              | the same chart (`serviceMonitor.enabled`)                              | –                                            |

It sits in `infra-controllers` and `dependsOn` the `prometheus-operator-crds`
HelmRelease, so the ServiceMonitor CRD exists before the chart applies one.

`crds: CreateReplace` matters: by default Flux creates a chart's CRDs on
install but never updates them, so a chart upgrade that adds a report field
would fail against the old CRD.

## 2. What runs and where

| Pod                               | Node                                   | Volume                               | Memory request / limit |
| --------------------------------- | -------------------------------------- | ------------------------------------ | ---------------------- |
| `trivy-operator`                  | any worker                             | none                                 | 128Mi / 512Mi          |
| `trivy-server-0`                  | any worker                             | 5Gi `longhorn-single` (CVE database) | 256Mi / 1Gi            |
| `scan-vulnerabilityreport-*` jobs | any worker, at most 2 at once          | none                                 | 128Mi / 1Gi each       |
| `node-collector-*` jobs           | each node in turn, tpi-node-2 included | host paths, read-only                | 128Mi / 1Gi            |

The scan jobs run in `trivy-system`, not in the workload's namespace. They pull
the image being scanned with the workload's own `imagePullSecrets`, so private
images (muse on `ghcr.io/hklinjan`) need nothing extra.

## 3. Settings that matter on this cluster

| Setting                                     | Why                                                                                                                        |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `operator.builtInTrivyServer: true`         | one copy of the CVE database (several hundred MB) in `trivy-server`; scan jobs query it instead of each downloading it     |
| `operator.scanJobsConcurrentLimit: 2`       | the default 10 would put 10 GB of scan jobs on 8 GB workers                                                                |
| `trivy.resources.limits.memory: 1Gi`        | the 500M default runs out of memory on large images (Longhorn, Grafana)                                                    |
| `operator.sbomGenerationEnabled: false`     | SBOM reports are the largest objects and all land in the k3s datastore; not needed to see vulnerabilities                  |
| `operator.scannerReportTTL: 24h`            | reports expire daily, so unchanged images are rescanned against new CVEs                                                   |
| `trivy.ignoreUnfixed: true`                 | only findings that an upgrade can fix                                                                                      |
| `operator.metricsVulnIdEnabled: false`      | a metric series per CVE would be thousands of series in one Prometheus                                                     |
| `nodeCollector.tolerations` (control-plane) | node checks run one node at a time; without this the job for tpi-node-2 stays `Pending` and blocks the workers' checks too |
| `trivy.storageClassName: longhorn-single`   | the database can be downloaded again ([ADR 0013](../decisions/0013-single-replica-storage.md))                             |

`trivyOperator.scanJobTolerations` does **not** reach the node-collector; it
has its own `nodeCollector.tolerations`.

## 4. The reports

Every report is a Kubernetes object, named after the workload it describes and
stored in the same namespace.

| Report                                                  | What it checks                                                                        | Scope                  |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------- | ---------------------- |
| `VulnerabilityReport`                                   | CVEs in an image's OS packages and libraries                                          | per container          |
| `ConfigAuditReport`                                     | manifest settings: root user, privilege escalation, missing limits, … (`KSV…` checks) | per workload           |
| `ExposedSecretReport`                                   | keys, tokens and passwords baked into image layers                                    | per container          |
| `RbacAssessmentReport`, `ClusterRbacAssessmentReport`   | over-broad Roles and ClusterRoles                                                     | per role               |
| `InfraAssessmentReport`, `ClusterInfraAssessmentReport` | node and control-plane settings                                                       | per node               |
| `ClusterComplianceReport`                               | CIS 1.23, NSA 1.0, Pod Security baseline and restricted, built from the reports above | cluster, every 6 hours |

The CIS and NSA node checks expect kubeadm file paths (`/etc/kubernetes`,
`/var/lib/etcd`). k3s keeps its configuration in `/var/lib/rancher/k3s` and
runs the control plane inside one binary, so some node checks report findings
that don't apply. Read those results as hints, not a score.

Reports for old ReplicaSets stay until their TTL runs out. After a rollout,
read the report of the current ReplicaSet: `kubectl -n <ns> get rs` shows
which one has pods.

## 5. Fixing findings

**Manifest findings (`ConfigAuditReport`).** Fix them in Git. Muse is the
example: its first report had 3 high, 4 medium and 7 low findings. This block in
`apps/base/muse/deployment.yaml` cleared all but four:

```yaml
spec:
  template:
    spec:
      automountServiceAccountToken: false # the app never calls the Kubernetes API
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000 # the image's own `node` user
        runAsGroup: 1000
        fsGroup: 1000 # makes the root-owned volume writable for 1000
        fsGroupChangePolicy: OnRootMismatch # only walks the volume when ownership is wrong
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: muse
          env:
            - name: HOME # yt-dlp's cache, on the writable /tmp
              value: /tmp
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir:
            sizeLimit: 1Gi
```

Before setting `readOnlyRootFilesystem`, check where the app writes: files
changed since the container started, outside its volumes, must get their own
`emptyDir`.

```bash
kubectl -n <ns> exec deploy/<name> -- sh -c \
  'find / -xdev -mmin -10 2>/dev/null | grep -v -E "^/(proc|sys|dev|data)"'
```

Findings left on muse on purpose:

| Check                          | Why it stays                                                                                          |
| ------------------------------ | ----------------------------------------------------------------------------------------------------- |
| KSV011 CPU not limited         | CPU limits throttle the pod even on an idle node (audio stutters); the memory limit protects the node |
| KSV020, KSV021 UID/GID ≤ 10000 | 1000 is the image's own `node` user; a higher UID would have no home directory or passwd entry        |
| KSV0125 untrusted registry     | only means something with an admission policy that lists allowed registries                           |

**Vulnerabilities (`VulnerabilityReport`).** Upgrade: a newer chart version or
image tag in Git. Third-party charts (Longhorn, the Grafana stack) carry most of
the findings and are fixed by upstream releases, not here.

## 6. Metrics

The ServiceMonitor is picked up without labels (`*SelectorNilUsesHelmValues:
false`, [guide 10](10-observability.md#3-kube-prometheus-stack)).

| Metric                                                                   | Labels worth knowing                                                      |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------- |
| `trivy_image_vulnerabilities`                                            | `namespace`, `resource_name`, `image_repository`, `image_tag`, `severity` |
| `trivy_resource_configaudits`                                            | `namespace`, `resource_name`, `severity`                                  |
| `trivy_image_exposedsecrets`                                             | `namespace`, `resource_name`, `severity`                                  |
| `trivy_role_rbacassessments`, `trivy_clusterrole_clusterrbacassessments` | `name`, `severity`                                                        |
| `trivy_cluster_compliance`                                               | `title`, `status`                                                         |

```promql
sum by (namespace) (trivy_image_vulnerabilities{severity="Critical"})
```

## Checkpoint

```bash
flux get hr -n trivy-system                       # trivy-operator Ready
kubectl -n trivy-system get pods                  # trivy-operator, trivy-server-0 Running; no Pending node-collector
kubectl -n trivy-system get pvc                   # data-trivy-server-0  Bound  longhorn-single
kubectl get vulnerabilityreports -A               # one per container, after the first pass
kubectl get configauditreports -A
kubectl get clusterinfraassessmentreports         # one per node (4)
kubectl get clustercompliancereports              # 4, summary filled within 6 hours
kubectl get servicemonitor -n trivy-system
```

- [ ] Prometheus → `sum by (severity) (trivy_image_vulnerabilities)` returns values
- [ ] `kubectl -n muse get configauditreports` for the current ReplicaSet shows
      only KSV011, KSV020, KSV021 and KSV0125

## Useful commands

```bash
# Summary per workload
kubectl get vulnerabilityreports -A -o wide
kubectl get configauditreports -A -o wide

# Failed manifest checks for one namespace
kubectl -n muse get configauditreports -o json | python3 -c '
import json, sys
for r in json.load(sys.stdin)["items"]:
    print(r["metadata"]["name"])
    for c in r["report"]["checks"]:
        if not c["success"]:
            print("  ", c["severity"], c["checkID"], c["title"])'

# Rescan a workload now: delete its report, the operator scans again
kubectl -n <ns> delete vulnerabilityreport <name>

kubectl -n trivy-system logs deploy/trivy-operator --tail=50   # scan errors, pull failures
kubectl -n trivy-system get jobs                               # running scans
```
