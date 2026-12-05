# 04 – Prepare the nodes

**Goal:** every node patched, with the packages and kernel settings k3s needs,
in one idempotent playbook.

## playbooks/prepare.yml

```yaml
- name: Prepare all cluster nodes
  hosts: k3s_cluster
  become: true

  tasks:
    - name: Set hostname to match the inventory name
      ansible.builtin.hostname:
        name: "{{ inventory_hostname }}"

    - name: Update apt cache and upgrade packages
      ansible.builtin.apt:
        update_cache: true
        cache_valid_time: 3600
        upgrade: dist

    - name: Install base packages
      ansible.builtin.apt:
        name:
          - curl
          - chrony # correct time, needed for TLS
          - open-iscsi # Longhorn
          - nfs-common # Longhorn backups
        state: present

    - name: Enable and start iscsid
      ansible.builtin.systemd_service:
        name: iscsid
        enabled: true
        state: started

    - name: Switch kernel to cgroup v2
      ansible.builtin.replace:
        path: <boot config file> # see "cgroup v2" below
        regexp: 'systemd\.unified_cgroup_hierarchy=0'
        replace: "systemd.unified_cgroup_hierarchy=1"
      notify: Reboot node

    - name: Check whether a reboot is required
      ansible.builtin.stat:
        path: /var/run/reboot-required
      register: reboot_file

    - name: Reboot if updates require it
      ansible.builtin.reboot:
      when: reboot_file.stat.exists

  handlers:
    - name: Reboot node
      ansible.builtin.reboot:
```

!!! note "Added later"
    The playbook also bind-mounts NVMe folders into `/var/lib` and prepares
    the nodes for Longhorn (`cryptsetup`, kernel modules, multipathd
    blacklist) – see [07 – Longhorn](07-longhorn.md#1-node-prerequisites-ansible).

## Concepts

| Concept                    | Meaning                                                                     |
| -------------------------- | --------------------------------------------------------------------------- |
| play                       | `hosts` + `become` + a list of tasks                                        |
| task                       | one module call with a readable `name`                                      |
| `become: true`             | every task runs with sudo                                                   |
| `{{ inventory_hostname }}` | the host's name from the inventory                                          |
| `register`                 | saves a task's result in a variable                                         |
| `when`                     | runs a task only if the condition is true                                   |
| handler                    | a task that runs only when `notify`-ed by a task that **changed** something |

## cgroup v2

!!! danger "Why this task exists"
The RK1 Ubuntu image boots with `systemd.unified_cgroup_hierarchy=0`
(cgroup v1). Current Kubernetes refuses to run the kubelet on cgroup v1, so
the k3s server crashed on start. Switching the boot option to `=1` fixes it.

Find the file holding the boot options:

```bash
uv run ansible tpi-node-2 -b -m shell \
  -a "grep -rl 'unified_cgroup_hierarchy' /boot /etc/default /etc/kernel 2>/dev/null"
```

Check the result on all nodes:

```bash
uv run ansible all -a "stat -fc %T /sys/fs/cgroup"    # cgroup2fs = v2, tmpfs = v1
```

## Run

```bash
uv run ansible-playbook playbooks/prepare.yml --syntax-check
uv run ansible-playbook playbooks/prepare.yml --check --diff
uv run ansible-playbook playbooks/prepare.yml
uv run ansible-playbook playbooks/prepare.yml     # second run
```

## Checkpoint

- Second run: `changed=0`, `failed=0` on all nodes
- `/sys/fs/cgroup` is `cgroup2fs` everywhere
- `cat /etc/machine-id` differs per node (the nodes are cloned images, so worth checking)
