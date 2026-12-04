# Replace a failed worker

!!! info "When"
    A worker is NotReady and won't recover, or it was reflashed.

1. Remove it from the cluster (if the cluster is up):
   ```bash
   kubectl drain nodeX --ignore-daemonsets --delete-emptydir-data
   kubectl delete node nodeX
   ```
2. Reflash or fix the node.
3. Forget its old host key and trust the new one:
   ```bash
   ssh-keygen -R <ip>
   ssh-keyscan -t ed25519 <ip> >> ~/.ssh/known_hosts
   ```
4. Copy the SSH key again: `ssh-copy-id ubuntu@<ip>`
5. Check Ansible reaches it: `uv run ansible nodeX -m ping`
6. Reprovision:
   ```bash
   uv run ansible-playbook playbooks/prepare.yml playbooks/site.yml --limit nodeX
   ```

!!! success "Done when"
    `kubectl get nodes` shows nodeX `Ready`.
