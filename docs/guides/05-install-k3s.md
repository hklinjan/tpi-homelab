# 05 – Install k3s

**Goal:** a running k3s cluster – tpi-node-2 as server, tpi-node-1, 3 and 4 as
agents – installed by the official `k3s-io/k3s-ansible` collection.

## 1. Install the collection

A **collection** is a package of ready-made playbooks, roles and modules.

```yaml
# ansible/requirements.yml
collections:
  - name: https://github.com/k3s-io/k3s-ansible.git
    type: git
    version: master
```

```bash
uv run ansible-galaxy collection install -r requirements.yml
uv add --dev netaddr     # needed by the collection's ipwrap filter, on the laptop
```

The collection lands in `~/.ansible/collections` (outside the repo); only
`requirements.yml` is committed.

## 2. Variables

Added to `group_vars/k3s_cluster/main.yml`:

```yaml
k3s_version: v1.37.3+k3s1
api_endpoint: "{{ hostvars[groups['server'][0]]['ansible_host'] }}"
extra_server_args: "--disable traefik"
token: "{{ vault_k3s_token }}"
```

| Variable            | Why                                                           |
| ------------------- | ------------------------------------------------------------- |
| `k3s_version`       | pinned, so a rebuilt node joins with the same version         |
| `api_endpoint`      | derived from the `server` group – always the real server's IP |
| `extra_server_args` | Traefik off; Envoy Gateway comes later through Flux           |

!!! note "Changed later"
    `extra_server_args` is now
    `--disable traefik --disable local-storage --node-taint node-role.kubernetes.io/control-plane:NoSchedule`:
    `local-path` is replaced by Longhorn and the server is kept free of
    ordinary workloads – see [07 – Longhorn](07-longhorn.md#3-disable-local-path).
| `token`             | join secret, from the vault                                   |

Flannel (the k3s default CNI) stays on – see [ADR 0008](../decisions/0008-keep-flannel.md).

!!! note "Group names are fixed"
The collection's playbooks target `k3s_cluster`, `server` and `agent`.
Other group names mean "no hosts matched" and nothing is installed.

## 3. Wrapper playbook

```yaml
# ansible/playbooks/site.yml
- name: Install k3s
  ansible.builtin.import_playbook: k3s.orchestration.site
```

## 4. Run

```bash
uv run ansible-playbook playbooks/site.yml --syntax-check
uv run ansible-playbook playbooks/site.yml --list-hosts   # server plays: tpi-node-2 only
uv run ansible-playbook playbooks/site.yml
uv run ansible-playbook playbooks/site.yml                # second run: little or no change
```

To start over: `uv run ansible-playbook k3s.orchestration.reset`
(add `--limit agent` to reset only the agents).

## Checkpoint

```text
$ kubectl get nodes
NAME         STATUS   ROLES           VERSION
tpi-node-1   Ready    <none>          v1.37.3+k3s1
tpi-node-2   Ready    control-plane   v1.37.3+k3s1
tpi-node-3   Ready    <none>          v1.37.3+k3s1
tpi-node-4   Ready    <none>          v1.37.3+k3s1
```

`<none>` is normal for workers.

## Errors I hit

| Symptom                                                                                                         | Cause                                    | Fix                                                                               |
| --------------------------------------------------------------------------------------------------------------- | ---------------------------------------- | --------------------------------------------------------------------------------- |
| `ipwrap failed: Failed to import ... (netaddr)`                                                                 | Python library missing on the laptop     | `uv add --dev netaddr`                                                            |
| Hangs at **Enable and start K3s agent**; agent log: `failed to get CA certs ... 127.0.0.1:6444 ... EOF` / `503` | agents pointed at the wrong server       | derive `api_endpoint` from the `server` group; reset agents, rerun                |
| Server log: `kubelet is configured to not run on a host using cgroup v1`                                        | image boots with cgroup v1               | switch to cgroup v2 in [04 – Prepare](04-prepare-nodes.md), full reset, reinstall |
| `kubectl`: `localhost:8080 ... connection refused`                                                              | ran on an agent, which has no kubeconfig | use the laptop or the server (`sudo k3s kubectl` as fallback)                     |

Useful while debugging:

```bash
sudo journalctl -u k3s -f          # on the server
sudo journalctl -u k3s-agent -f    # on an agent
curl -k https://<server-ip>:6443/ping   # expect: pong
```
