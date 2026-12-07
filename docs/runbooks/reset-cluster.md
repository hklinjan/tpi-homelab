# Reset and reinstall the cluster

!!! info "When"
    The install is broken beyond patching, the server has to move to another
    module, or to test that the cluster really rebuilds from the repo.

!!! danger "Destroys everything in the cluster"
    All workloads and persistent volume data on the nodes are deleted.

1. Check that each slot has the IP the inventory expects →
   [Hardware](../architecture/hardware.md#check-which-module-is-in-which-slot).
   If a DHCP reservation changed, refresh the SSH host keys:
   ```bash
   ssh-keygen -R <ip>
   ssh-keyscan -t ed25519 <ip> >> ~/.ssh/known_hosts
   ```
   Then check sudo works on every node:
   ```bash
   uv run ansible all -b -a whoami
   ```
   If it fails on a node whose IP changed, its sudo password is in the other
   node's `host_vars/<node>/vault.yml`: swap the two files' contents.

2. Uninstall k3s from all nodes:
   ```bash
   uv run ansible-playbook k3s.orchestration.reset
   ```
   Only the agents: add `--limit agent`.

   If a node's role changed in the inventory since the last install, it fails
   with `No such file or directory: k3s-uninstall.sh` (or
   `k3s-agent-uninstall.sh`): the playbook picks the script by the new role,
   but the node has the old one. Run the script it does have:
   ```bash
   uv run ansible all -m shell -a 'ls /usr/local/bin/ | grep uninstall || echo none'
   uv run ansible <node> -b -a k3s-uninstall.sh        # was a server
   uv run ansible <node> -b -a k3s-agent-uninstall.sh  # was an agent
   ```

3. Wipe the old data on the NVMe. The reset leaves Longhorn's disk config and
   replicas there, and a fresh Longhorn would find them:
   ```bash
   uv run ansible k3s_cluster -b -m shell \
     -a 'rm -rf /mnt/nvme/longhorn/* /mnt/nvme/rancher/* /mnt/nvme/kubelet/*'
   ```

4. Install again:
   ```bash
   uv run ansible-playbook playbooks/prepare.yml
   uv run ansible-playbook playbooks/site.yml
   ```
   `site.yml` also writes a new kubeconfig. If it doesn't work →
   [Restore laptop access](restore-laptop-access.md), step 6.

5. Bootstrap Flux (needs a GitHub PAT in `GITHUB_TOKEN`):
   ```bash
   flux bootstrap github --owner=hklinjan --repository=tpi-homelab \
     --branch=main --path=clusters/homelab --personal
   ```
   This adds a new deploy key to the GitHub repo. Delete the old one in the
   repo's settings.

6. Recreate the 1Password token Secret →
   [Recreate the 1Password token](onepassword-token.md).

7. cert-manager makes a new homelab CA (it's self-signed in the cluster, not
   backed up), so browsers stop trusting `*.lab.internal`. Remove the old
   "homelab" CA from each client and trust the new one →
   [Envoy Gateway, client setup](../guides/09-envoy-gateway.md#6-client-setup-once-per-machine).

!!! success "Done when"
    `kubectl get nodes` shows 4 nodes `Ready` with tpi-node-2 as
    `control-plane`, and `flux get kustomizations -A` shows everything `Ready`.
