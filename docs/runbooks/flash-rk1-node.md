# Flash an RK1 node

!!! info "When"
A node needs a clean OS: broken install, failed disk, or starting over.
Afterwards continue with [Replace a worker](replace-worker.md) or
[Rebuild the server](rebuild-server.md).

Prepare node os image by downloading the **ubuntu-22.04-3 server image**

## Links

[Turing PI Firmware](https://firmware.turingpi.com/turing-rk1/ubuntu_22.04_rockchip_linux/v1.33/)
[BMC UI](http://192.168.0.100/login?redirect=%2Finfo)

1. Navigate to BMC UI
2. Login
3. click Flash Node
4. select the downloaded image, it should have the `.img` extension
5. Flash the image to the node's boot device using the BMC.
6. Power the node on and watch the serial console or BMC log until it boots.
7. Log in once with the image's default user and set a new password.
8. Check the address it got matches the DHCP reservation:
   ```bash
   ip -4 addr show
   ```
   And that the reservation belongs to this slot: the IP should stop answering
   when you power this slot off from the BMC
   ([details](../architecture/hardware.md#check-which-module-is-in-which-slot)).

## Known issue: `bad geometry` on NVMe

A node failed to boot because its ext4 filesystem was larger than its NVMe
partition (`bad geometry`).

!!! success "Done when"
`ssh ubuntu@<ip>` works and the node has its reserved IP.
