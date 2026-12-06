# 0004 Envoy Gateway instead of ingress-nginx

Date: 2026-12-02 · Status: accepted (2026-12-06)

## Context
Need a way to route traffic into the cluster. Want to learn the Gateway API,
the successor to the Ingress API.

## Decision
Use Envoy Gateway, installed by Flux. One shared `Gateway` (owned by
infrastructure) with HTTP/HTTPS listeners; each app attaches an `HTTPRoute`.
cert-manager issues TLS certificates via Gateway API support.

The Gateway API CRDs themselves are owned by k3s (its bundled
`gateway-api-crd` HelmChart); Flux installs only Envoy Gateway's own CRDs.
Which CA signs the certificates: [ADR 0011](0011-private-ca-lab-internal.md).

## Consequences
+ Standard, future-proof Gateway API
+ Clear split: infrastructure owns the Gateway, apps own their routes
- Fewer tutorials and examples than ingress-nginx
- Gateway API CRDs must be installed before configs and apps (handled by dependsOn)
- Gateway API CRD version follows the k3s version, not the Envoy Gateway chart;
  check compatibility when upgrading either
