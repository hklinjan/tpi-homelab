# 08 – External Secrets with 1Password

**Goal:** apps get Kubernetes Secrets whose values live in 1Password, so no
secret value is ever committed. External Secrets Operator (ESO) reads them
through a 1Password service account.

Why this and not SOPS: [ADR 0010](../decisions/0010-external-secrets-1password.md).

```mermaid
flowchart LR
  op[("1Password<br/>vault: homelab")]
  subgraph cluster["k3s cluster"]
    tok["Secret<br/>onepassword-sa-token<br/>(created by hand)"]
    css["ClusterSecretStore<br/>onepassword"]
    es["ExternalSecret<br/>(per app)"]
    sec["Secret<br/>(generated)"]
    pod["App pod"]
  end
  tok --> css
  css -- "SDK, read" --> op
  es --> css
  es -- "writes" --> sec --> pod
```

## 1. 1Password side

1. A vault named **`homelab`** holding one item per app (e.g. item `muse` with
   fields `discord-bot-token`, `youtube-api-key`, …).
2. A **service account** with read access to that vault only. Its token is the
   one secret that can't come from 1Password itself.

## 2. Bootstrap secret (the only manual step)

ESO needs the service account token before it can read anything else. It is
created by hand and **is not in Git**:

```bash
read -rs OP_TOKEN        # paste the token; nothing is echoed or stored in history
kubectl create secret generic onepassword-sa-token \
  -n external-secrets --from-literal=token="$OP_TOKEN"
unset OP_TOKEN
```

After a cluster rebuild this has to be done again – see
[Recreate the 1Password token](../runbooks/onepassword-token.md).

## 3. Controller (infra-controllers)

```text
infrastructure/controllers/external-secrets/
  kustomization.yaml
  namespace.yaml        # external-secrets
  repository.yaml       # HelmRepository https://charts.external-secrets.io
  release.yaml
```

```yaml
# infrastructure/controllers/external-secrets/release.yaml (values)
  chart:
    spec:
      chart: external-secrets
      version: "2.15.0"
  values:
    installCRDs: true
    nodeSelector: &cp
      node-role.kubernetes.io/control-plane: "true"
    tolerations: &tol
      - { key: node-role.kubernetes.io/control-plane, operator: Exists, effect: NoSchedule }
    webhook:
      nodeSelector: *cp
      tolerations: *tol
    certController:
      nodeSelector: *cp
      tolerations: *tol
```

| Value                       | Why                                                        |
| --------------------------- | ---------------------------------------------------------- |
| `installCRDs: true`         | the chart brings the `ExternalSecret` / `SecretStore` CRDs |
| `nodeSelector` + `tolerations` | all three ESO pods run on the server (tpi-node-2), next to the control plane, not on the workers |
| `&cp` / `*cp`               | YAML anchors: define once, reuse for webhook and certController |

## 4. Store (infra-configs)

The `ClusterSecretStore` needs ESO's CRDs, so it lives in `infrastructure/configs/`
and is applied by `infra-configs`, which `dependsOn: infra-controllers`.

```yaml
# infrastructure/configs/cluster-secret-store.yaml
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: onepassword
spec:
  provider:
    onepasswordSDK:
      vault: homelab
      integrationInfo:
        name: tpi-homelab
        version: v1.0.0
      auth:
        serviceAccountSecretRef:
          name: onepassword-sa-token
          key: token
          namespace: external-secrets
```

`ClusterSecretStore` (not `SecretStore`) so any namespace can use it.

## 5. Using it in an app

One `ExternalSecret` per app, next to its manifests. `remoteRef.key` is
`<item>/<field>` in the store's vault:

```yaml
# apps/base/muse/es.yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: muse
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: onepassword
  target:
    name: muse-secret          # the Secret ESO creates
  data:
    - secretKey: DISCORD_TOKEN
      remoteRef:
        key: muse/discord-bot-token
```

The Deployment then reads `muse-secret` like any Secret (`envFrom` /
`secretKeyRef`). A changed value in 1Password reaches the Secret within
`refreshInterval`; pods only see it after a restart.

## Checkpoint

```text
$ kubectl get clustersecretstore
NAME          STATUS   CAPABILITIES   READY
onepassword   Valid    ReadWrite      True

$ kubectl get externalsecret -A
NAMESPACE   NAME   STORE         REFRESH INTERVAL   STATUS         READY
muse        muse   onepassword   1h                 SecretSynced   True
```

## Useful commands

```bash
kubectl describe externalsecret <name> -n <ns>       # events show sync errors
kubectl -n external-secrets logs deploy/external-secrets --tail=50
kubectl annotate externalsecret <name> -n <ns> force-sync=$(date +%s) --overwrite   # sync now
```
