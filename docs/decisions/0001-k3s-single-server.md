# 0001 k3s with 1 server and 3 workers

Date: 2026-12-02 · Status: accepted

## Context
Four Turing RK1 nodes on a Turing Pi 2. Need a lightweight Kubernetes that runs
well on ARM and is simple to operate while learning.

## Decision
Use k3s with one server (control plane) and three agents (workers), using the
default SQLite datastore. Traefik is disabled; ingress will come from Envoy Gateway (0004, planned).

## Consequences
+ Light on resources, single binary, arm64 supported
+ Simple to install and reason about
- The server is a single point of failure → back up `/var/lib/rancher/k3s/server/`
- Later option: 3 servers with embedded etcd for HA (inventory change only)
