# 0009 Longhorn as the only storage

Date: 2026-12-05 · Status: accepted

## Context
Apps need persistent volumes that survive a node failure. k3s's built-in
`local-path` stores data on one node's disk only: if that node dies, the data
is unreachable. Every node has a 500 GB NVMe drive.

## Decision
Install Longhorn (pinned chart, via Flux) as the only StorageClass and the
default; disable k3s's `local-path` (`--disable local-storage`). Every volume
gets 3 replicas, spread over the NVMe drives of **all four nodes**, including
the tainted server – Longhorn tolerates the control-plane taint.

## Consequences
+ Volumes survive a dead node; with 4 nodes and 3 replicas there is a spare to
  rebuild on
+ ~4 × 500 GB raw capacity, snapshots, a UI, and a path to off-cluster backups
+ One StorageClass: apps don't have to choose
- Every write goes over the network to 3 nodes: slower than a local disk
- Longhorn's own pods use RAM and CPU on every node (the 8 GB nodes feel it)
- Node prerequisites (iSCSI, modules, multipathd blacklist) managed in Ansible
- The server also does storage I/O
- No fast node-local option; if needed, a Longhorn StorageClass with
  `numberOfReplicas: "1"` and `dataLocality: strict-local`, not `local-path`
- Replicas are not backups: a backup target is still to do
