# 02 – Secrets with ansible-vault

**Goal:** the k3s token and sudo password stored encrypted in the repo, with the
vault password backed up in 1Password.

!!! info "What ansible-vault is"
`ansible-vault` ships with Ansible – no server to run. It encrypts a YAML file
with AES-256 using one password, and Ansible decrypts it automatically during
a run. It is **not** HashiCorp Vault.

## 1. Generate the k3s token

```bash
openssl rand -hex 32
```

A random string the nodes use to join the cluster. Keep it for step 4.

## 2. Create the vault password file (outside the repo)

```bash
mkdir -p ~/.ansible
openssl rand -base64 32 > ~/.ansible/vault_pass.txt
chmod 600 ~/.ansible/vault_pass.txt
```

`ansible.cfg` points at it:

```ini
[defaults]
vault_password_file = ~/.ansible/vault_pass.txt
```

## 3. Back up the vault password in 1Password

!!! danger "Lose this password, lose the vault"
WSL resets or reinstalls wipe `~/.ansible/`. Without the password,
`vault.yml` cannot be decrypted.

Stored in 1Password as **tpi-homelab ansible-vault**. Via CLI:

```bash
op item create --category=password --title="tpi-homelab ansible-vault" \
  password="$(cat ~/.ansible/vault_pass.txt)"
```

## 4. Create the encrypted vaults

Secrets are split by scope: cluster-wide secrets in the group vault, node
credentials in one vault per node.

**Cluster secrets:**

```bash
uv run ansible-vault create inventory/group_vars/k3s_cluster/vault.yml
```

```yaml
vault_k3s_token: "<token from step 1>"
```

**Per-node credentials** – one file for each of tpi-node-1–tpi-node-4:

```bash
uv run ansible-vault create inventory/host_vars/tpi-node-1/vault.yml
```

```yaml
vault_become_password: "<sudo password for this node>"
```

`main.yml` references these by name (see [01 – Ansible setup](01-ansible-setup.md));
Ansible picks the right `host_vars/` file for each node automatically.

!!! note "Why per node"
The repo layout is the same whatever the passwords are, so it reveals nothing
about how they relate, and a single node's password can be rotated on its own.

## Everyday commands

| Task           | Command                                  |
| -------------- | ---------------------------------------- |
| View           | `uv run ansible-vault view <vault file>` |
| Edit           | `uv run ansible-vault edit <vault file>` |
| Pick an editor | `export EDITOR=nano`                     |

## Committing the vault

| File                                         | Commit?                  |
| -------------------------------------------- | ------------------------ |
| `inventory/group_vars/k3s_cluster/vault.yml` | yes – encrypted          |
| `inventory/host_vars/*/vault.yml`            | yes – encrypted          |
| `~/.ansible/vault_pass.txt`                  | never – outside the repo |

Before the first commit, confirm every vault file is encrypted:

```bash
head -qn1 inventory/group_vars/*/vault.yml inventory/host_vars/*/vault.yml
# each line: $ANSIBLE_VAULT;1.1;AES256
```

A plain-text version, once committed, stays in Git history forever.

## Checkpoint

```bash
uv run ansible tpi-node-1 -m debug -a "msg={{ token | length }}"
```

prints `64` – the vault decrypts and the token is wired up.

## Later option: 1Password as the only copy

Replace the password file with a script Ansible runs to fetch it:

```bash
# ansible/vault-pass.sh  (chmod +x, safe to commit)
#!/bin/sh
op read "op://Homelab/ansible-vault/password"
```

```ini
vault_password_file = ./vault-pass.sh
```

Requires the `op` CLI working inside WSL.
