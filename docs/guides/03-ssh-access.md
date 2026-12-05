# 03 – SSH access and first contact

**Goal:** Ansible logs in to all 4 nodes with SSH keys and can become root.

## 1. SSH key in WSL

WSL has its own `~/.ssh`, separate from Windows.

```bash
ls ~/.ssh/id_ed25519.pub || ssh-keygen -t ed25519
```

## 2. Trust the nodes' host keys

Ansible can't answer SSH's "continue connecting (yes/no)?" prompt, so accept each
host key once:

```bash
ssh-keyscan -t ed25519 192.168.0.110 192.168.0.188 192.168.0.180 192.168.0.131 \
  >> ~/.ssh/known_hosts
```

!!! warning "Don't disable host key checking"
`host_key_checking = False` hides the warning that tells you you're talking
to the wrong machine.

## 3. Copy the key to every node

```bash
for ip in 192.168.0.110 192.168.0.188 192.168.0.180 192.168.0.131; do
  ssh-copy-id ubuntu@$ip
done
```

Asks each node's login password once. Afterwards `ssh ubuntu@<ip>` logs in
without a password.

## 4. sudo password

The nodes require a password for sudo. Each node's password is stored in its own
vault, `host_vars/<node>/vault.yml`, as `vault_become_password`, and used through
`ansible_become_password` in `main.yml`
(see [02 – Secrets](02-secrets-ansible-vault.md)). No `-K` needed.

## Checkpoint

```bash
uv run ansible all -m ping            # 4x "pong"
uv run ansible all -b -a "whoami"     # 4x "root"
```

## Errors I hit

| Error                                                                                    | Cause                                            | Fix                                                          |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------ |
| `ssh_askpass: exec(/usr/bin/ssh-askpass): No such file` + `Host key verification failed` | host keys not yet trusted; WSL has no GUI prompt | step 2                                                       |
| `Permission denied (publickey,password)`                                                 | WSL key not on the nodes                         | step 3, run from inside WSL                                  |
| `discovered Python interpreter at /usr/bin/python3.10` warning                           | Ansible guessing the interpreter                 | `ansible_python_interpreter: /usr/bin/python3` in `main.yml` |
| `CryptographyDeprecationWarning: DSA is deprecated`                                      | library notice, harmless                         | optional: `export PYTHONWARNINGS="ignore:DSA is deprecated"` |

## Notes

- **Reflashed node** gets a new host key → SSH refuses with
  `REMOTE HOST IDENTIFICATION HAS CHANGED`. Fix: `ssh-keygen -R <ip>`, then
  connect once. See [Replace a worker](../runbooks/replace-worker.md).
- **Fixed IPs:** the node IPs are DHCP leases; set DHCP reservations in the router
  so they never change (k3s workers join via the server IP).
