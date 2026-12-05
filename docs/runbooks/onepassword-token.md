# Recreate the 1Password token

!!! info "When"
    - After a cluster rebuild or `flux bootstrap` on a fresh cluster: the
      `onepassword` store shows `InvalidProviderConfig` or similar, and no
      ExternalSecret syncs.
    - When rotating the 1Password service account token.

The token Secret is the only piece of the secrets setup that is not in Git
(see [08 – External Secrets](../guides/08-external-secrets.md)).

1. In 1Password, open the service account for this cluster (read access to the
   `homelab` vault) and copy its token. When rotating: create the new token
   first, keep the old one until step 4 passes.
2. Replace the Secret:
   ```bash
   kubectl create namespace external-secrets --dry-run=client -o yaml | kubectl apply -f -
   read -rs OP_TOKEN        # paste the token
   kubectl create secret generic onepassword-sa-token \
     -n external-secrets --from-literal=token="$OP_TOKEN" \
     --dry-run=client -o yaml | kubectl apply -f -
   unset OP_TOKEN
   ```
3. Make ESO pick it up now instead of at the next retry:
   ```bash
   kubectl -n external-secrets rollout restart deploy/external-secrets
   flux reconcile kustomization infra-configs --with-source
   ```
4. Check:
   ```bash
   kubectl get clustersecretstore onepassword
   kubectl get externalsecret -A
   ```
5. When rotating: revoke the old token in 1Password.

!!! success "Done when"
    `onepassword` is `Valid` / `True`, and every ExternalSecret is
    `SecretSynced` / `True`.
