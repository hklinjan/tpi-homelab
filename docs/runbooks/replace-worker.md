# Replace a failed worker

!!! info "When"
    A worker (tpi-node-1, 3 or 4) is `NotReady` and won't recover, or it was reflashed.
    For tpi-node-2 (the server) see [Rebuild the server](rebuild-server.md).

All commands run from `ansible/` in WSL, unless marked otherwise.

1. Remove it from the cluster:
   ```bash
   kubectl drain tpi-node-X --ignore-daemonsets --delete-emptydir-data   # skip if unreachable
   kubectl delete node tpi-node-X
   kubectl -n kube-system delete secret tpi-node-X.node-password.k3s --ignore-not-found
   ```
   The last line avoids `Node password rejected` when the reflashed node rejoins
   under the same name.

2. Reflash or fix the node → [Flash an RK1 node](flash-rk1-node.md).

3. Forget the old host key and trust the new one:
   ```bash
   ssh-keygen -R <ip>
   ssh-keyscan -t ed25519 <ip> >> ~/.ssh/known_hosts
   ```

4. Copy the SSH key again:
   ```bash
   ssh-copy-id ubuntu@<ip>
   ```

5. If the sudo password changed with the new image, update the node's vault:
   ```bash
   uv run ansible-vault edit inventory/host_vars/tpi-node-X/vault.yml
   ```

6. Check Ansible reaches it and can become root:
   ```bash
   uv run ansible tpi-node-X -m ping
   uv run ansible tpi-node-X -b -a whoami      # root
   ```

7. Prepare the OS (includes the cgroup v2 switch and a reboot):
   ```bash
   uv run ansible-playbook playbooks/prepare.yml --limit tpi-node-X
   ```

8. Join it to the cluster (the server is included so the play has its details;
   nothing changes on it):
   ```bash
   uv run ansible-playbook playbooks/site.yml --limit tpi-node-X,tpi-node-2
   ```

!!! success "Done when"
    `kubectl get nodes` shows tpi-node-X `Ready` with version `v1.37.3+k3s1`.
