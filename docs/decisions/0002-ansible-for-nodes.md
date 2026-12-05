# 0002 Ansible for node setup and k3s install

Date: 2026-12-02 · Status: accepted

## Context

Nodes must be rebuildable: a failed node should be reflashed and rejoined
without manual steps.

## Decision

Use Ansible for everything on the machines: OS preparation (`prepare.yml`) and
the k3s install via the official `k3s-io/k3s-ansible` collection (`site.yml`).
A fixed join token and API endpoint let any node rejoin on its own.

## Consequences

- Rebuilding a node = one `ansible-playbook ... --limit tpi-node-X`
- Idempotent: reruns are safe
- Agentless, only SSH and Python on the nodes

* Ansible had to be learned first
* Ansible stops at the cluster boundary; inside the cluster Flux takes over (0003)
