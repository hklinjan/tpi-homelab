# Cheatsheet

Run from `ansible/`.

## Ansible

| Task                 | Command                                                       |
| -------------------- | ------------------------------------------------------------- |
| Show inventory tree  | `uv run ansible-inventory --graph`                            |
| Show one host's vars | `uv run ansible-inventory --host tpi-node-1`                  |
| Ping all             | `uv run ansible all -m ping`                                  |
| Command on a group   | `uv run ansible agent -a "uptime"`                            |
| Command as root      | `uv run ansible all -b -a "whoami"`                           |
| Run a playbook       | `uv run ansible-playbook playbooks/<name>.yml`                |
| Install k3s          | `uv run ansible-playbook playbooks/site.yml`                  |
| Reset k3s            | `uv run ansible-playbook k3s.orchestration.reset`             |
| Dry run              | `uv run ansible-playbook playbooks/<name>.yml --check --diff` |
| One node only        | `... --limit tpi-node-3`                                      |
| Debug connection     | `uv run ansible tpi-node-1 -m ping -vvv`                      |

## Vault

| Task            | Command                                        |
| --------------- | ---------------------------------------------- |
| Create          | `uv run ansible-vault create <file>`           |
| View            | `uv run ansible-vault view <file>`             |
| Edit            | `uv run ansible-vault edit <file>`             |
| Check encrypted | `head -1 <file>` → `$ANSIBLE_VAULT;1.1;AES256` |

## SSH

| Task                | Command                                              |
| ------------------- | ---------------------------------------------------- |
| Trust host keys     | `ssh-keyscan -t ed25519 <ips> >> ~/.ssh/known_hosts` |
| Copy key            | `ssh-copy-id ubuntu@<ip>`                            |
| Forget old host key | `ssh-keygen -R <ip>`                                 |
