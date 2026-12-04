# 0006 Ansible secrets in ansible-vault, password in 1Password

Date: 2026-12-04 · Status: accepted

## Context
Ansible needs the k3s join token and the nodes' sudo password. They must not be
in Git in plain text, and must survive a WSL reset.

## Decision
Store them encrypted with ansible-vault and committed: the cluster token in
`group_vars/k3s_cluster/vault.yml`, each node's sudo password in its own
`host_vars/<node>/vault.yml`, so the layout reveals nothing about the passwords. The vault password lives in
`~/.ansible/vault_pass.txt`, backed up in 1Password.

## Consequences
+ Built into Ansible, no extra service
+ Secrets versioned with the repo
- The vault password is a single point of loss → must stay in 1Password
- Later option: read the password straight from 1Password (`vault-pass.sh`)
