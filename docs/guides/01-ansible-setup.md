# 01 – Ansible setup

**Goal:** Ansible installed (pinned in the repo) and an inventory describing the 4 nodes.

!!! info "Where Ansible runs"
Ansible runs only on the **control node** – the laptop, inside WSL.
Nothing is installed on the cluster nodes; Ansible reaches them over SSH
and uses the Python that Ubuntu already ships.

## Install Ansible with uv

Ansible is a dev dependency of the `tpi-homelab` uv project, so the version is
pinned in `uv.lock` and a fresh clone gets the same version with `uv sync`.

```bash
cd ~/projects/tpi-homelab
uv add --dev ansible
uv run ansible --version
```

Every Ansible command is run through uv:

```bash
uv run ansible ...
uv run ansible-playbook ...
uv run ansible-vault ...
```

(Or `source .venv/bin/activate` once per terminal and drop the `uv run`.)

!!! warning "Don't mix installs"
A system-wide Ansible (`apt` / `sudo pip`) can shadow the uv one and fail with
`ModuleNotFoundError: No module named 'ansible'`. Use `uv run` and ignore or
remove the system copy.

## Folder layout

```
ansible/
├── ansible.cfg
├── inventory/
│   ├── hosts.yml
│   ├── group_vars/
│   │   └── k3s_cluster/
│   │       ├── main.yml     # readable settings
│   │       └── vault.yml    # encrypted cluster secrets (see 02 – Secrets)
│   └── host_vars/
│       ├── tpi-node-1/vault.yml  # encrypted per-node secrets
│       ├── tpi-node-2/vault.yml
│       ├── tpi-node-3/vault.yml
│       └── tpi-node-4/vault.yml
└── playbooks/
```

All commands below are run from inside `ansible/`, so `ansible.cfg` is picked up.

## ansible.cfg

```ini
[defaults]
inventory = inventory/hosts.yml
vault_password_file = ~/.ansible/vault_pass.txt
```

## Inventory: hosts.yml

```yaml
k3s_cluster:
  children:
    server:
      hosts:
        tpi-node-2: { ansible_host: <ip> }
    agent:
      hosts:
        tpi-node-1: { ansible_host: <ip> }
        tpi-node-3: { ansible_host: <ip> }
        tpi-node-4: { ansible_host: <ip> }
```

- `tpi-node-1` … `tpi-node-4` are friendly names; `ansible_host` is the real address.
- `server` and `agent` let playbooks target the control plane or the workers.
- `k3s_cluster` is the parent group – its name must match the `group_vars/` folder.

## Group variables: main.yml

```yaml
ansible_user: ubuntu
ansible_become_password: "{{ vault_become_password }}"
ansible_python_interpreter: /usr/bin/python3
token: "{{ vault_k3s_token }}"
```

| Variable                     | Kind                | Meaning                                                                       |
| ---------------------------- | ------------------- | ----------------------------------------------------------------------------- |
| `ansible_user`               | connection variable | SSH user                                                                      |
| `ansible_become_password`    | connection variable | sudo password for `become`, filled per node from `host_vars/<node>/vault.yml` |
| `ansible_python_interpreter` | connection variable | Python on the node; set explicitly to silence the discovery warning           |
| `token`                      | our own             | k3s join token, read from the vault                                           |

`ansible_*` names are official – Ansible acts on them. `vault_*` names are only a
convention showing the value lives in `vault.yml`.

## Checkpoint

```bash
uv run ansible-inventory --graph
```

shows `server` → tpi-node-2 and `agent` → tpi-node-1, 3, 4 under `k3s_cluster`.
