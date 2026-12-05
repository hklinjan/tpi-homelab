# Restore laptop access

!!! info "When"
    WSL was reset or reinstalled, or working from a new machine. The cluster is fine;
    only the control side is gone.

1. Clone the repo and install the tools:
   ```bash
   git clone <repo-url> ~/projects/tpi-homelab
   cd ~/projects/tpi-homelab
   uv sync
   ```

2. Restore the vault password from 1Password (item **tpi-homelab ansible-vault**):
   ```bash
   mkdir -p ~/.ansible
   nano ~/.ansible/vault_pass.txt       # paste the password
   chmod 600 ~/.ansible/vault_pass.txt
   ```

3. Install the k3s collection:
   ```bash
   cd ansible
   uv run ansible-galaxy collection install -r requirements.yml
   ```

4. New SSH key, trust the nodes, copy the key:
   ```bash
   ssh-keygen -t ed25519
   ssh-keyscan -t ed25519 <ip1> <ip2> <ip3> <ip4> >> ~/.ssh/known_hosts
   for ip in <ip1> <ip2> <ip3> <ip4>; do ssh-copy-id ubuntu@$ip; done
   ```

5. Check Ansible:
   ```bash
   uv run ansible all -m ping
   uv run ansible all -b -a whoami
   ```

6. Get the kubeconfig from the server (tpi-node-2):
   ```bash
   mkdir -p ~/.kube
   ssh ubuntu@<tpi-node-2-ip> "sudo cat /etc/rancher/k3s/k3s.yaml" > ~/.kube/config
   sed -i 's/127.0.0.1/<tpi-node-2-ip>/' ~/.kube/config
   chmod 600 ~/.kube/config
   ```
   Or rerun `uv run ansible-playbook playbooks/site.yml`, which copies it too.

!!! success "Done when"
    `uv run ansible all -m ping` returns 4 pongs and `kubectl get nodes` works from WSL.
