# Nodes

| Name | Slot | Memory | MAC | IP | Role | OS | Python |
|---|---|---|---|---|---|---|---|
| tpi-node-1 | 1 | 32 GB | 4E:C8:2C:2E:3C:9F | 192.168.0.110 | agent (worker) | Ubuntu | 3.10 |
| tpi-node-2 | 2 | 16 GB | 32:0C:3D:DD:4C:C5 | 192.168.0.188 | server (control plane) | Ubuntu | 3.10 |
| tpi-node-3 | 3 | 8 GB | BE:CC:CC:30:1B:E8 | 192.168.0.180 | agent (worker) | Ubuntu | 3.10 |
| tpi-node-4 | 4 | 8 GB | E2:D8:BA:1B:8B:90 | 192.168.0.131 | agent (worker) | Ubuntu | 3.10 |

- SSH user: `ubuntu` (key login; sudo credentials in `host_vars/<node>/vault.yml`)
- IPs are DHCP reservations in the router, keyed by the module's MAC. The MAC
  belongs to the RK1 module, not the slot: moving a module moves its IP.
- The router can't name reservations: its "Device Name" column is the hostname
  the node sends, so it shows whatever `prepare.yml` last set.
- Slots 1 and 2 were checked with the BMC. Slots 3 and 4 are not checked yet
  (see [Hardware](../architecture/hardware.md#check-which-module-is-in-which-slot)).

!!! warning "Inventory names follow the IP, not the slot"
    Ansible names each host after its inventory entry (`prepare.yml` sets the
    hostname), so a wrong reservation silently puts a name and role on the
    wrong module. This happened once: slots 1 and 2 had each other's IPs, and
    the k3s server landed on the 32 GB module.
