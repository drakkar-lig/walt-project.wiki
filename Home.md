Cette page va apparaître très bientot

## Boot-up steps

 1. The board is powered on and starts its firmware

 2. The firmware starts a network bootloader stored on its local disk or flash device

 3. The network bootloader runs its DHCP client procedure in order to get its IP address + the address of the TFTP server
    The type of node is passed to the DHCP server by using the VCI (vendor class identifier) or UCI (user class identifier) field of the DHCP request

 4. The DHCP server (on the walt server) has a hook allowing to detect a lease has been delivered.
When this happens, a python executable called walt-dhcp-event is run (with mac, ip and vci/uci as parameters).
This allows to send a node registration request to walt-server-daemon

 5. If the node is new:
walt-server-daemon ensures the default image for this model of node is downloaded and mounted. (This step may last a long time if it involves downloading an image from the docker hub.)
when the image is ready and mounted, a symlink <tftp_root>/nodes/{mac_address} -> <tftp_root>/images/<docker_image>/fs, that is to the corresponding filesystem, is created.








