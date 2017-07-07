Cette page va apparaître très bientot

## Boot-up steps

 1. The board is powered on and starts its firmware

 2. The firmware starts a network bootloader<sup id="a1">[1](#f1)</sup> stored on its local disk or flash device

 3. The network bootloader runs its DHCP client procedure in order to get its IP address + the address of the TFTP server
    The type of node is passed to the DHCP server by using the VCI (vendor class identifier) or UCI (user class identifier) field of the DHCP request

 4. The DHCP server (on the walt server) has a hook allowing to detect a lease has been delivered.
When this happens, a python executable called walt-dhcp-event is run (with mac, ip and vci/uci as parameters).
This allows to send a node registration request to walt-server-daemon

 5. If the node is new:
walt-server-daemon ensures the default image for this model of node is downloaded and mounted. (This step may last a long time if it involves downloading an image from the docker hub.)
when the image is ready and mounted, a symlink `<tftp_root>/nodes/{mac_address} -> <tftp_root>/images/<docker_image>/fs`, that is to the corresponding filesystem, is created.

 6. The network bootloader loads and executes a second stage script stored in `<tftp_root>/boot/` using tftp
Having such a second boot stage script stored on the server will allow to update the boot procedure when we update the server, if needed in the future.

 7. The network bootloader tries to load `<tftp_root>/nodes/{mac_address}/{node_model}/kernel` using tftp, or reboot if it fails (supposedly the walt image is not ready yet)

 8. The network bootloader starts the kernel (with the optional dtb), with the following kernel options `init=<tftp_root>/bin/walt-init ip=dhcp root=/dev/nfs nfsroot=<server_ip>:/var/lib/walt/nodes/{mac_address},nfsvers=3 <etc>`

 9. The kernel starts, mounts the NFS share and then calls `/usr/local/bin/walt-init`, which is the intermediate init system

 10. walt-init starts the NFS watchdog process (to periodically check that the NFS share is accessible and reboot otherwise)

 11. walt-init starts the minimal network service (to handle soft reboot & blink requests)

 12. walt-init mounts a union of the NFS root and a virtual filesystem in RAM (to keep the NFS share read-only)

 13. walt-init calls `/sbin/init` in a chroot on top of the union

 14. The walt image OS starts up

<b id="f1">1</b> pc nodes require an intermediate grub2 bootloader, which launches ipxe network bootloader executable, compiled as a linux kernel. rpi nodes use directly u-boot. [↩](#a1)
<b id="f2">2</b> Footnote content here. [↩](#a2)
<b id="f3">3</b> Footnote content here. [↩](#a3)
<b id="f4">4</b> Footnote content here. [↩](#a4)
<b id="f5">5</b> Footnote content here. [↩](#a5)
<b id="f6">6</b> Footnote content here. [↩](#a6)