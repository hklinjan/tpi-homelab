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

## Longhorn

| Task               | Command                                                              |
| ------------------ | -------------------------------------------------------------------- |
| Release status     | `flux get hr -n longhorn-system`                                     |
| Nodes and disks    | `kubectl -n longhorn-system get nodes.longhorn.io`                   |
| Volumes            | `kubectl -n longhorn-system get volumes.longhorn.io`                 |
| UI                 | `kubectl -n longhorn-system port-forward svc/longhorn-frontend 8080:80` |
| Node preflight     | `longhornctl check preflight --kube-config ~/.kube/config`           |

## External Secrets

| Task                | Command                                                                          |
| ------------------- | -------------------------------------------------------------------------------- |
| Store healthy?      | `kubectl get clustersecretstore`                                                 |
| All ExternalSecrets | `kubectl get externalsecret -A`                                                  |
| Why not syncing     | `kubectl describe externalsecret <name> -n <ns>`                                 |
| Sync now            | `kubectl annotate externalsecret <name> -n <ns> force-sync=$(date +%s) --overwrite` |

## Gateway and certificates

| Task                | Command                                                                          |
| ------------------- | -------------------------------------------------------------------------------- |
| Gateway status      | `kubectl get gateway -n envoy-gateway-system`                                     |
| All routes          | `kubectl get httproute -A`                                                       |
| Why route not working | `kubectl describe httproute <name> -n <ns>`                                    |
| Certificates        | `kubectl get certificate -A`                                                     |
| Why cert not ready  | `kubectl describe certificate <name> -n <ns>`                                    |
| Export CA cert      | `kubectl -n cert-manager get secret homelab-ca -o jsonpath='{.data.ca\.crt}' \| base64 -d > homelab-ca.crt` |

## Monitoring

| Task                  | Command                                                                     |
| --------------------- | --------------------------------------------------------------------------- |
| Release status        | `flux get hr -n monitoring`                                                 |
| Pods and nodes        | `kubectl -n monitoring get pods -o wide`                                    |
| Grafana               | `https://grafana.lab.internal` (login in 1Password: `grafana-admin`)        |
| Prometheus targets    | `kubectl -n monitoring port-forward svc/kps-prometheus 9090` → `/targets`   |
| Alertmanager          | `kubectl -n monitoring port-forward svc/kps-alertmanager 9093`              |
| Alloy UI              | `kubectl -n monitoring port-forward ds/alloy 12345`                         |
| Alloy errors          | `kubectl -n monitoring logs ds/alloy -c alloy --tail=50`                    |
| Format Alloy config   | `docker run --rm -v "$PWD/infrastructure/monitoring/alloy:/work" -w /work grafana/alloy:v1.22.0 fmt -w config.alloy` |
| All monitors          | `kubectl get servicemonitor,podmonitor -A`                                  |
| OTLP endpoint (apps)  | `alloy.monitoring.svc:4317` (gRPC), `:4318` (HTTP)                          |

## Security scanning

| Task                    | Command                                                              |
| ----------------------- | -------------------------------------------------------------------- |
| Release status          | `flux get hr -n trivy-system`                                        |
| Vulnerabilities summary | `kubectl get vulnerabilityreports -A -o wide`                        |
| Manifest findings       | `kubectl get configauditreports -A -o wide`                          |
| One report in full      | `kubectl -n <ns> get configauditreport <name> -o yaml`               |
| Secrets in images       | `kubectl get exposedsecretreports -A -o wide`                        |
| Node checks             | `kubectl get clusterinfraassessmentreports`                          |
| Compliance              | `kubectl get clustercompliancereports`                               |
| Rescan now              | `kubectl -n <ns> delete vulnerabilityreport <name>`                  |
| Running scans           | `kubectl -n trivy-system get jobs`                                   |
| Scan errors             | `kubectl -n trivy-system logs deploy/trivy-operator --tail=50`       |
| Criticals by namespace  | PromQL `sum by (namespace) (trivy_image_vulnerabilities{severity="Critical"})` |

## SSH

| Task                | Command                                              |
| ------------------- | ---------------------------------------------------- |
| Trust host keys     | `ssh-keyscan -t ed25519 <ips> >> ~/.ssh/known_hosts` |
| Copy key            | `ssh-copy-id ubuntu@<ip>`                            |
| Forget old host key | `ssh-keygen -R <ip>`                                 |
