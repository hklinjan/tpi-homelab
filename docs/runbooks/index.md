# Runbooks

Step-by-step procedures for when something breaks or needs doing. Short,
numbered, copy-paste. Each ends with a "Done when" check.

| Situation | Runbook |
|---|---|
| A worker is dead or was reflashed | [Replace a worker](replace-worker.md) |
| The server (tpi-node-2) is broken | [Rebuild the server](rebuild-server.md) |
| A node needs a clean OS | [Flash an RK1 node](flash-rk1-node.md) |
| Start the cluster over | [Reset and reinstall](reset-cluster.md) |
| New k3s version | [Upgrade k3s](upgrade-k3s.md) |
| WSL reset or new laptop | [Restore laptop access](restore-laptop-access.md) |
| Change a node's password | [Rotate a node's sudo password](rotate-sudo-password.md) |
| Fresh cluster, or rotate the ESO token | [Recreate the 1Password token](onepassword-token.md) |

All commands run from `ansible/` in WSL unless a step says otherwise.
