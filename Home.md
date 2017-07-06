# Node bootup procedure
## Background

On the first WalT prototype (2012), nodes were using the *u-boot* bootloader, in a version that had just been ported to raspberry pi boards.

There was some important bugs (related to the network adapter). Thus we switched to using *kexec*.
kexec is a feature of the linux kernel that allows to chainload another kernel.
Thus we had a minimal linux operating system on the SD card, that was responsible for connecting to the WalT server and boot the selected WalT image.
The filesystem was accessed through NFS and the kernel (to be kexec-ed) was at the root of the WalT image.

kexec is not working correctly on *raspberry pi 2* (4 cores). Actually kexec needs to have only one core enabled before it performs the switch to the new kernel.
Disabling the 3 other cores is not handled (possible?) on this CPU architecture. 
Thus the most straightforward way to make it work should be to disable SMP on the first kernel (i.e. make it run on a single core), but kernels modified
for the raspberry pi do not work correctly in this configuration (they hang on boot).

As a result, I tested the new version of u-boot (official one from denx because the rpi port has been added) and it works well (september 2016).

## walt image structure

In order to support several node models in WalT, we have to know which node model(s) a given image supports. For example, some images may support
@rpi@ (B/B+), @rpi2@ and @rpi3@ boards.

Thus we now have one subdirectory for each node model supported at the root of the image.

In this directory (e.g @/rpi2@), we have:
* the @kernel@ file
* optionally a @dtb@ file (device-tree blob)

## Bootup steps

    1. The board is powered on and starts its firmware  
    2. The firmware starts u-boot as a 2nd stage bootloader stored on the SD card  
    3. u-boot starts the 1st stage script stored on the SD card  
    4. u-boot runs its DHCP client procedure in order to gets its IP address + the address of the TFTP server (i.e. the walt server), or reboots if it fails.
The model of node is passed to the DHCP server by using the VCI field (vendor class identifier) of the DHCP request.
The VCI is set on u-boot side by a line such as @setenv bootp_vci "rpi3"@.  
    5. The DHCP server (on the walt server) has a hook allowing to detect a lease has been delivered.
When this happens, a python executable called @walt-dhcp-event@ is run (with mac, ip and vci as parameters).
This allows to send a node registration request to @walt-server-daemon@  
    6. If the node is new:  
* @walt-server-daemon@ ensures the default image for this model of node is downloaded and mounted. (This step may last a long time if it involves downloading an image from the docker hub.)
* when the image is ready and mounted, a symlink @/var/lib/walt/nodes/{mac_address} -> /var/lib/walt/images/<image_path>/fs@ is created 
*#* u-boot loads and executes the second stage script @/var/lib/walt/boot/{node_model}.uboot@ using *tftp*
Having such a second boot stage script stored on the server will allow to update the boot procedure when we update the server, if needed in the future. 
*#* u-boot tries to load @/var/lib/walt/nodes/{mac_address}/{node_model}/kernel@ using *tftp*, or reboot if it fails (supposedly the walt image is not ready yet)
*#* u-boot tries to load @/var/lib/walt/nodes/{mac_address}/{node_model}/dtb@ using *tftp*;
## if this succeeds, we continue
## if it fails, u-boot tries to load @/var/lib/walt/nodes/{mac_address}/{node_model}/nodtb@; this is an empty file indicating that the kernel of this image does not come with an associated dtb file. If this also fails, the node reboots.
# u-boot starts the kernel (with the optional dtb), with the following kernel options
@init=/usr/local/bin/walt-init root=/dev/nfs nfsroot=<server_ip>:/var/lib/walt/nodes/{mac_address},nfsvers=3 panic=10 <etc>@
# the kernel starts, mounts the *NFS* share and then calls @/usr/local/bin/walt-init@
# walt-init starts the watchdog process (to periodically check that the NFS share is accessible and reboot otherwise)
# walt-init mounts a union of the NFS root and a virtual filesystem in RAM (to keep the NFS share read-only)
# walt-init calls @/sbin/init@ in a chroot on top of the union
# the walt image OS starts up