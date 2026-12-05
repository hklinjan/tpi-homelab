# 0004 Envoy Gateway instead of ingress-nginx

Date: 2026-12-02 · Status: proposed (planned, not implemented yet)

## Context
Need a way to route traffic into the cluster. Want to learn the Gateway API,
the successor to the Ingress API.

## Decision
Use Envoy Gateway, installed by Flux. One shared `Gateway` (owned by
infrastructure) with HTTP/HTTPS listeners; each app attaches an `HTTPRoute`.
cert-manager issues TLS certificates via Gateway API support.

## Consequences
+ Standard, future-proof Gateway API
+ Clear split: infrastructure owns the Gateway, apps own their routes
- Fewer tutorials and examples than ingress-nginx
- Gateway API CRDs must be installed before configs and apps (handled by dependsOn)
