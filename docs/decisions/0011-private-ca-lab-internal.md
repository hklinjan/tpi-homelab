# 0011 Private CA and lab.internal until there is a real domain

Date: 2026-12-06 · Status: accepted

## Context
The Gateway ([ADR 0004](0004-envoy-gateway.md)) needs hostnames and TLS
certificates. The goal is Let's Encrypt with a Cloudflare DNS-01 solver, but no
domain has been bought yet, and Let's Encrypt only issues for public names.

Options for a name without a domain:

- `.local`: reserved for mDNS; many OSes never send it to the normal DNS server
- `.lab` or other made-up TLDs: may become real public TLDs (new gTLD round)
- `nip.io` / `sslip.io`: often blocked by router DNS-rebinding protection
- `.internal`: reserved by ICANN (2024) for private use, never public

## Decision
Use `*.lab.internal` hostnames with certificates from a private CA run by
cert-manager: a self-signed root `homelab-ca` and a `homelab-ca` ClusterIssuer.
The Gateway is annotated with that issuer; cert-manager issues one wildcard
certificate for the HTTPS listener. Names resolve via the hosts file or router
DNS. Clients trust the CA once by importing its certificate.

## Consequences
+ Full Gateway + cert-manager flow works today, with no domain and no cost
+ Moving to Let's Encrypt later is small: add an ACME ClusterIssuer, change the
  Gateway annotation and the hostnames
+ No Let's Encrypt rate limits while experimenting
- Every client must import the CA certificate; a rebuilt cluster makes a new
  CA that must be trusted again
- Not reachable or trusted from outside the LAN
- Hostnames change when the real domain arrives (bookmarks, hosts entries)
