# Hardware

Four Turing RK1 compute modules in a Turing Pi 2 board.

```mermaid
flowchart TB
  subgraph tpi["Turing Pi 2"]
    bmc["BMC<br/>power, flashing, serial console"]
    s1["Slot 1 · tpi-node-1<br/>worker"]
    s2["Slot 2 · tpi-node-2<br/>k3s server"]
    s3["Slot 3 · tpi-node-3<br/>worker"]
    s4["Slot 4 · tpi-node-4<br/>worker"]
  end
  bmc --- s1 & s2 & s3 & s4
```

## Nodes

| Node       | Slot | Module     | Role   | Boot | OS     | Memory (GB) | Storage (GB) | Storage type |
| ---------- | ---- | ---------- | ------ | ---- | ------ | ----------- | ------------ | ------------ |
| tpi-node-1 | 1    | Turing RK1 | worker | eMMC | Ubuntu | 32          | 500          | NVMe         |
| tpi-node-2 | 2    | Turing RK1 | server | eMMC | Ubuntu | 16          | 500          | NVMe         |
| tpi-node-3 | 3    | Turing RK1 | worker | eMMC | Ubuntu | 8           | 500          | NVMe         |
| tpi-node-4 | 4    | Turing RK1 | worker | eMMC | Ubuntu | 8           | 500          | NVMe         |

## Architecture notes

- **CPU architecture:** arm64. k3s, Flux, Envoy Gateway, cert-manager and Longhorn
  all ship arm64 images; check this for any app before adding it.
- **BMC:** used to power-cycle and reflash a node without touching the board.
- **Storage:** Longhorn replicates volumes (3 replicas) across the NVMe drives
  of all four nodes, including the server. Data lives in `/var/lib/longhorn`,
  bind-mounted from `/mnt/nvme/longhorn`. Longhorn is the only StorageClass;
  k3s's built-in `local-path` is disabled.

## Known issues

- A node failed to boot because its ext4 filesystem was larger than its NVMe
  partition ("bad geometry"). Fix belongs in the flash runbook.
- Slots 1 and 2 once had each other's DHCP reservations, so the k3s server ran
  on the 32 GB module in slot 1. Fixed by swapping the reservations and
  rebuilding. See [Nodes](../reference/nodes.md).

## Check which module is in which slot

The OS (eMMC), RAM and MAC are all on the RK1 module; only the NVMe stays with
the slot. So check the slot ↔ IP mapping before installing k3s:

1. Power one slot off from the BMC:
   ```bash
   tpi power off --node 1
   ```
2. Ping every node IP. The one that stops answering is in that slot.
3. Power it back on (`tpi power on --node 1`) and repeat for the other slots.
4. Cross-check the memory: `free -g` on each IP should match the table above.
