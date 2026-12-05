# Reset and reinstall the cluster

!!! info "When"
    The install is broken beyond patching, or to test that the cluster really
    rebuilds from the repo.

!!! danger "Destroys everything in the cluster"
    All workloads and persistent volume data on the nodes are deleted.

1. Uninstall k3s from all nodes:
   ```bash
   uv run ansible-playbook k3s.orchestration.reset
   ```
   Only the agents: add `--limit agent`.

2. Install again:
   ```bash
   uv run ansible-playbook playbooks/prepare.yml
   uv run ansible-playbook playbooks/site.yml
   ```

3. The server has a new CA, so the old kubeconfig no longer works →
   [Restore laptop access](restore-laptop-access.md), step 6.

!!! success "Done when"
    `kubectl get nodes` shows 4 nodes `Ready`.
