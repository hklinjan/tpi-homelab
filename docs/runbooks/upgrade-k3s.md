# Upgrade k3s

!!! info "When"
    A new k3s release is wanted (security fix, new Kubernetes version).

!!! warning "Before you start"
    - Read the k3s release notes for every version you skip over.
    - Upgrade **one Kubernetes minor version at a time** (e.g. 1.37 → 1.38, not 1.37 → 1.39).
    - Back up the server first (see [Rebuild the server](rebuild-server.md)).

1. Check the current versions:
   ```bash
   kubectl get nodes
   ```

2. Set the new version in `inventory/group_vars/k3s_cluster/main.yml`:
   ```yaml
   k3s_version: v1.xx.y+k3s1
   ```

3. Run the collection's upgrade playbook (server first, then agents):
   ```bash
   uv run ansible-playbook k3s.orchestration.upgrade
   ```

4. Commit the version change:
   ```bash
   git commit -am "chore(k3s): upgrade to v1.xx.y+k3s1"
   ```

!!! success "Done when"
    `kubectl get nodes` shows all 4 nodes `Ready` on the new version, and
    `kubectl get pods -A` shows nothing stuck in `CrashLoopBackOff` or `Pending`.

## If it goes wrong

Set `k3s_version` back to the previous value and run the upgrade playbook again.
Downgrading across a minor version is not supported – that's what the backup is for.
