# 0013 Single-replica Longhorn volumes for self-replicating or disposable data

Date: 2026-12-07 · Status: accepted

Refines [ADR 0009](0009-longhorn-storage.md): Longhorn stays the only storage,
but not every volume gets 3 replicas.

## Context
[ADR 0009](0009-longhorn-storage.md) gives every volume 3 Longhorn replicas.
Two new workloads don't benefit from that:

- **NATS JetStream** already replicates each stream to 3 servers (R3). With 3
  Longhorn replicas under each server, every message is stored 9 times, and
  every write crosses the network twice: once for Raft, once for Longhorn.
- **Prometheus, Loki and Tempo** ([ADR 0012](0012-grafana-observability-stack.md))
  hold lab data that can be lost. They write constantly, which on 3 replicas
  means constant network and disk traffic on all nodes.

## Decision
Add a second StorageClass `longhorn-single` (in `infrastructure/configs/longhorn/`):

- `numberOfReplicas: "1"`, `dataLocality: strict-local`: one copy, on the
  same node as the pod
- `volumeBindingMode: WaitForFirstConsumer`: the volume is created where the
  pod is scheduled
- `reclaimPolicy: Retain`: deleting a PVC keeps the data until removed by hand

Use it only for data that is replicated by the application itself (NATS) or
that may be lost (monitoring). `longhorn` (3 replicas) stays the default for
everything else.

## Consequences
+ Local-disk write speed with Longhorn's snapshots, UI and volume expansion
+ About a third of the disk use for these volumes
+ No hostPath or `local-path` volumes; one storage system to operate
- A pod with a `strict-local` volume can only run on that node. If the node is
  down, the pod stays Pending until it is back:
  NATS runs with 2 of 3 servers, monitoring stops
- Losing a node's disk loses that volume for good: NATS rebuilds it from the
  other servers; monitoring history is gone
- Retained volumes pile up after uninstalls and must be deleted in the
  Longhorn UI
- Choosing a StorageClass is now a decision for each app
