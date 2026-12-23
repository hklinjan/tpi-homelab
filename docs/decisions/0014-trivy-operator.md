# 0014 Trivy Operator for in-cluster security scanning

Date: 2026-12-23 · Status: accepted

## Context
Nothing checks the images or manifests running in the cluster. Most workloads
are third-party charts whose images get new CVEs after they are deployed, and
own images (muse on `ghcr.io/hklinjan`) are now built here too. Manifests are
written by hand, so settings like running as root or privilege escalation are
easy to miss. The cluster is arm64 with 8 GB workers, and the result should be
visible with the tools already in place (kubectl, Prometheus, Grafana).

Options considered:

- **Trivy Operator**: scans what is actually running (images, manifests, RBAC,
  nodes) and keeps the results as Kubernetes objects next to each workload;
  Prometheus metrics built in; arm64 images
- **Kubescape operator**: similar coverage with a stronger compliance focus,
  but more components and its UI and history live in a cloud service
- **Trivy in CI only**: scans own images at build time, but misses
  third-party charts and CVEs published after the build
- **Admission policies (Kyverno, Gatekeeper)**: block bad manifests at apply
  time, but say nothing about vulnerabilities; worth adding later, not instead

## Decision
Run Trivy Operator from its Helm chart in `trivy-system`, in
`infra-controllers`, with:

- the built-in Trivy server, so the CVE database is downloaded once
- at most 2 scan jobs at a time, 1 Gi memory each
- vulnerability, config audit, exposed secret, RBAC and node scans on; SBOM
  reports off
- only fixable vulnerabilities reported, reports expiring after 24 hours so
  unchanged images are rescanned
- a ServiceMonitor for Prometheus, without per-CVE metrics

Details: [guide 11](../guides/11-security-scanning.md).

## Consequences
+ Every running image is rescanned daily, including third-party charts
+ Findings are next to the workload (`kubectl get configauditreports -n muse`)
  and counted in Prometheus
+ Private images are scanned with the workload's own pull secret
+ The same scanner (Trivy) can run in CI later for own images
- Reports are objects in the k3s datastore; thousands of them add load to the
  single server (SBOMs are off for this reason)
- Scan jobs use CPU and memory on the workers several times a day
- CIS and NSA node checks assume kubeadm paths; on k3s some results don't
  apply and must be read with care
- Reporting only: nothing stops a bad manifest from being applied
- Most findings sit in upstream images (Longhorn, Grafana stack) and can only be
  fixed by waiting for their releases
