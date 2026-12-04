# Nodes

| Name | IP | Role | OS | Python |
|---|---|---|---|---|
| node1 | 192.168.0.110 | server (control plane) | Ubuntu | 3.10 |
| node2 | 192.168.0.188 | agent (worker) | Ubuntu | 3.10 |
| node3 | 192.168.0.180 | agent (worker) | Ubuntu | 3.10 |
| node4 | 192.168.0.131 | agent (worker) | Ubuntu | 3.10 |

- SSH user: `ubuntu` (key login; sudo credentials in `host_vars/<node>/vault.yml`)
- DHCP Reservations are done, so node ip should be static
