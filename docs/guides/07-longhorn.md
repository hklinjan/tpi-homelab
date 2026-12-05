# 07 – Longhorn storage

**Goal:** replicated block storage on the NVMe drives of all four nodes, as the
cluster's only (and default) StorageClass, installed by Flux.

Why Longhorn and not k3s's `local-path`: [ADR 0009](../decisions/0009-longhorn-storage.md).

## 1. Node prerequisites (Ansible)

Longhorn attaches volumes over iSCSI and needs a few packages and kernel
modules on every node. Added to `playbooks/prepare.yml`:

```yaml
    - name: Install base packages
      ansible.builtin.apt:
        name:
          - curl
          - chrony        # correct time, needed for TLS
          - open-iscsi    # Longhorn volumes (iSCSI)
          - nfs-common    # Longhorn RWX volumes and backups
          - cryptsetup    # Longhorn encrypted volumes
        state: present

    - name: Enable and start iscsid
      ansible.builtin.systemd_service:
        name: iscsid
        enabled: true
        state: started

    - name: Load kernel modules for Longhorn now and on every boot
      community.general.modprobe:
        name: "{{ item }}"
        state: present        # load it now
        persistent: present   # write /etc/modules-load.d/<module>.conf
      loop: [iscsi_tcp, nfs, dm_crypt]

    - name: Keep multipathd away from Longhorn devices
      ansible.builtin.blockinfile:
        path: /etc/multipath.conf
        create: true
        mode: "0644"
        block: |
          blacklist {
              devnode "^sd[a-z0-9]+"
          }
      notify: Restart multipathd

  handlers:
    - name: Restart multipathd
      ansible.builtin.systemd_service:
        name: multipathd
        state: restarted
```

The data folder `/var/lib/longhorn` is bind-mounted from `/mnt/nvme/longhorn`
by the same playbook (see [04 – Prepare](04-prepare-nodes.md)), so volumes land
on the NVMe, not the eMMC.

| Item         | Why                                                                     |
| ------------ | ----------------------------------------------------------------------- |
| `iscsi_tcp`  | Longhorn exposes each volume to the node as an iSCSI device             |
| `nfs`        | RWX volumes and NFS backup targets                                      |
| `dm_crypt`   | encrypted volumes (optional, but cheap)                                 |
| multipathd   | Ubuntu runs it by default; it can grab Longhorn's `/dev/sd*` devices and break mounts ([KB](https://longhorn.io/kb/troubleshooting-volume-with-multipath/)) |

## 2. Preflight check

`longhornctl` runs a short-lived DaemonSet that checks every node. Install it on
the laptop (WSL is `amd64`), same version as the chart:

```bash
cd /tmp
curl -fLO https://github.com/longhorn/cli/releases/download/v1.13.0/longhornctl-linux-amd64
curl -fLO https://github.com/longhorn/cli/releases/download/v1.13.0/longhornctl-linux-amd64.sha256
sha256sum -c longhornctl-linux-amd64.sha256
install -m 0755 longhornctl-linux-amd64 /usr/local/bin/longhornctl
```

```bash
kubectl create namespace longhorn-system      # the checker runs in it; Flux adopts it later
longhornctl check preflight --kube-config ~/.kube/config
```

!!! warning "Don't run `longhornctl install preflight`"
    It installs packages on the nodes by itself. Ansible is the only thing that
    changes the nodes – fix findings in `prepare.yml`.

Expected result: no `error` entries except the `nfs` false positive (see
"Errors I hit"). Two warnings stay and are fine:

- `multipathd.service is running` – the checker only looks at the service, not
  the blacklist.
- `coredns ... fewer than 2 replicas` – not Longhorn's business.

## 3. Disable local-path

k3s ships its own `local-path` StorageClass as the default. Two defaults
conflict, so it's switched off in `group_vars/k3s_cluster/main.yml`:

```yaml
extra_server_args: "--disable traefik --disable local-storage --node-taint node-role.kubernetes.io/control-plane:NoSchedule"
```

```bash
uv run ansible-playbook playbooks/site.yml
kubectl get sc       # local-path is gone
```

Only do this while no PVC uses `local-path` (`kubectl get pvc -A`).

The same line taints the server, so ordinary workloads stay on the workers.
Longhorn tolerates the taint (below), so the server's NVMe still holds replicas.

## 4. Flux manifests

```text
infrastructure/controllers/
  kustomization.yaml          # resources: [longhorn, external-secrets]
  longhorn/
    kustomization.yaml        # namespace, repository, release
    namespace.yaml            # longhorn-system
    repository.yaml           # HelmRepository https://charts.longhorn.io
    release.yaml
```

```yaml
# infrastructure/controllers/longhorn/release.yaml (values)
  chart:
    spec:
      chart: longhorn
      version: "1.13.0"
  install: { crds: CreateReplace, remediation: { retries: 3 } }
  upgrade: { crds: CreateReplace, remediation: { retries: 3 } }
  values:
    defaultSettings:
      defaultDataPath: /var/lib/longhorn
      defaultReplicaCount: 3
      taintToleration: "node-role.kubernetes.io/control-plane:NoSchedule"
    longhornManager:
      tolerations:
        - { key: node-role.kubernetes.io/control-plane, operator: Exists, effect: NoSchedule }
    longhornDriver:
      tolerations:
        - { key: node-role.kubernetes.io/control-plane, operator: Exists, effect: NoSchedule }
```

| Value                          | Why                                                                  |
| ------------------------------ | -------------------------------------------------------------------- |
| `version: "1.13.0"`            | pinned; upgrades are a commit                                        |
| `defaultDataPath`              | the NVMe bind mount                                                  |
| `defaultReplicaCount: 3`       | 3 copies on 4 nodes → survives one node, with a spare to rebuild on |
| `taintToleration`              | Longhorn-managed pods (instance managers, CSI) run on the server too |
| `longhornManager/Driver.tolerations` | the chart's own pods (manager, driver deployer) do the same     |

The chart's StorageClass `longhorn` is the default out of the box
(`persistence.defaultClass: true`), so no value is needed for it.

The Flux Kustomization `infra-controllers` in `clusters/homelab/infrastructure.yml`
applies the folder; `apps` waits for it with `dependsOn`.

## 5. UI

The UI has **no authentication** – port-forward only, until it sits behind the
gateway with auth:

```bash
kubectl -n longhorn-system port-forward svc/longhorn-frontend 8080:80
```

Open <http://localhost:8080>.

## Checkpoint

```text
$ flux get hr -n longhorn-system
NAME      READY   MESSAGE
longhorn  True    Helm upgrade succeeded ... longhorn@1.13.0

$ kubectl -n longhorn-system get nodes.longhorn.io
NAME         READY   ALLOWSCHEDULING   SCHEDULABLE
tpi-node-1   True    true              True
tpi-node-2   True    true              True
tpi-node-3   True    true              True
tpi-node-4   True    true              True

$ kubectl get sc
NAME                 PROVISIONER          RECLAIMPOLICY   VOLUMEBINDINGMODE
longhorn (default)   driver.longhorn.io   Delete          Immediate
longhorn-static      driver.longhorn.io   Delete          Immediate
```

A PVC with `storageClassName: longhorn` goes `Bound`, and the UI shows the
volume with 3 healthy replicas on different nodes.

## Errors I hit

| Symptom | Cause | Fix |
| --- | --- | --- |
| Downloaded `longhornctl` is 9 bytes (`Not Found`) | copied the docs' `${VERSION}` placeholders literally; tag needs a `v`; wrong arch | use `v1.13.0` and `linux-amd64`; `curl -f` fails on 404 instead of saving the error page |
| `provided kubeconfig path does not exist: /.kube/config` | `longhornctl` doesn't expand the home directory | pass `--kube-config ~/.kube/config` |
| `namespaces "longhorn-system" not found` | the checker runs in that namespace, which Flux hadn't created yet | `kubectl create namespace longhorn-system` |
| Preflight: `[KernelModules] nfs is not loaded` | NFS is **built into** the Rockchip kernel (`CONFIG_NFS_FS=y`), so it never shows in `lsmod` | ignore – `[NFSv4] NFS4 is supported` in the same output confirms it works |
| Preflight: `cryptsetup is not installed`, `dm_crypt is not loaded` | not in the base image | added to `prepare.yml` (above) |
| Volumes would never schedule (caught before push) | `createDefaultDiskLabeledNodes: true` with no node labelled → no disks anywhere | removed the setting; all nodes get a disk |

Useful while debugging:

```bash
uv run ansible k3s_cluster -m shell -a "lsmod | grep iscsi_tcp"
grep -E "nfs" /lib/modules/$(uname -r)/modules.builtin    # on a node: built-in modules
kubectl -n longhorn-system get pods -o wide
kubectl -n longhorn-system logs -l app=longhorn-manager --tail=50
```

## Notes

- The nodes run the Rockchip vendor kernel `5.10.160`: fine for Longhorn's
  default V1 data engine, too old for the V2 (SPDK) engine. Leave V2 off.
- No backup target yet. Replicas protect against a dead node, not against
  deleting a volume. `nfs-common` is already there for an NFS target later.
- Removing Longhorn from Git does **not** uninstall it cleanly: Longhorn blocks
  deletion until the `deleting-confirmation-flag` setting is `true`.
