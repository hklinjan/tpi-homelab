# Rebuild the server

!!! info "When"
    tpi-node-2 (the only server) is broken. While it's down, `kubectl` doesn't work
    and nothing new gets scheduled; running pods on the workers keep running.

!!! danger "No server backup yet"
    Cluster state lives in `/var/lib/rancher/k3s/server/` on tpi-node-2 and is
    **not backed up yet**. If that disk is lost, the cluster has to be rebuilt
    from scratch (path B). Backups are a TODO.

## A. Server software broken, disk intact

1. Look at the log on tpi-node-2:
   ```bash
   sudo journalctl -u k3s -n 100
   ```
2. Re-converge it with Ansible:
   ```bash
   uv run ansible-playbook playbooks/prepare.yml --limit tpi-node-2
   uv run ansible-playbook playbooks/site.yml --limit tpi-node-2
   ```

## B. Server lost (reflashed or new disk)

The agents only trust the old server, so rebuild the whole cluster.

1. Flash tpi-node-2 → [Flash an RK1 node](flash-rk1-node.md), then steps 3–6 of
   [Replace a worker](replace-worker.md) for SSH and vault.
2. Reset and reinstall everything:
   ```bash
   uv run ansible-playbook k3s.orchestration.reset
   uv run ansible-playbook playbooks/prepare.yml
   uv run ansible-playbook playbooks/site.yml
   ```
3. Get a fresh kubeconfig → [Restore laptop access](restore-laptop-access.md), step 6.
4. `flux bootstrap ...` brings back everything defined in Git.
   Data in persistent volumes is only back if it was backed up.
5. Recreate the 1Password token Secret – it's not in Git →
   [Recreate the 1Password token](onepassword-token.md).

!!! success "Done when"
    `kubectl get nodes` shows 4 nodes `Ready`, tpi-node-2 as `control-plane`.
