# Rotate a node's sudo password

!!! info "When"
    Changing the `ubuntu` user's password on a node, routinely or after a leak.

1. Change it on the node:
   ```bash
   ssh ubuntu@<ip>
   passwd
   ```

2. Update that node's vault:
   ```bash
   uv run ansible-vault edit inventory/host_vars/tpi-node-X/vault.yml
   ```
   ```yaml
   vault_become_password: "<new password>"
   ```

3. Check:
   ```bash
   uv run ansible tpi-node-X -b -a whoami     # root
   ```

4. Commit the vault file:
   ```bash
   git commit -am "chore(ansible): rotate tpi-node-X credentials"
   ```

!!! success "Done when"
    `whoami` with `-b` returns `root` for that node.
