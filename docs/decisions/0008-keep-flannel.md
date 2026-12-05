# 0008 Keep Flannel as the CNI

Date: 2026-12-05 · Status: accepted

## Context
k3s ships Flannel as its network plugin. Cilium was considered for eBPF
networking, kube-proxy replacement and L2 load balancing. The nodes run the
Rockchip vendor kernel `5.10.160-rockchip`: it meets Cilium's minimum version,
but is built without `CONFIG_DEBUG_INFO_BTF` (`/sys/kernel/btf/vmlinux` missing),
which current Cilium requires.

## Decision
Keep the default Flannel CNI. Only Traefik is disabled.

## Consequences
+ Zero extra setup; Flux can run as soon as k3s is up
+ Network policies still work through k3s's embedded controller
- No Hubble visibility or Cilium L2 announcements; use ServiceLB / MetalLB instead
- Revisit if the nodes move to a kernel with BTF (reset + reinstall with
  `--flannel-backend=none --disable-network-policy`)
