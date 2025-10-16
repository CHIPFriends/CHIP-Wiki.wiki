| :warning: Broken Links Ahead! |
|:----------------------------------------------|
|This Wiki page is under construction. Feel free to contribute ([[Guidelines]]), fix broken links, restore images, update no longer valid statements, etc and help bring the CHIP wiki back to life. Let's revive the [archived CHIP wiki](https://web.archive.org/web/20201112031913/http://www.chip-community.org/index.php/Main_Page) and make it editable again. When all broken links and all other issues with this page are fixed, this header should be removed.|


















# Booting a new kernel and rootfs via NFS

























## Contents



  - [1 This is of
    no interest to people using CHIP as a debian
    box.](#This_is_of_no_interest_to_people_using_CHIP_as_a_debian_box.)
  - [2 My
    Uboot:](#My_Uboot:)
  - [3 To do any
    real kernel hacking or development you must use a serial
    cable.](#To_do_any_real_kernel_hacking_or_development_you_must_use_a_serial_cable.)
  - [4 Secret - if
    you want to boot another linux
    system](#Secret_-_if_you_want_to_boot_another_linux_system)



## This is of no interest to people using CHIP as a debian box.

I have not changed the uboot. I get the impression that earlier chips
may have had an different version.

  

## My Uboot:

\=\> version

U-Boot 2015.10 (Dec 22 2015 - 20:46:00 +0000) Allwinner Technology
arm-linux-gnueabihf-gcc (crosstool-NG linaro-1.13.1-4.9-2014.09 - Linaro
GCC 4.9-2014.09) 4.9.2 20140904 (prerelease) GNU ld (crosstool-NG
linaro-1.13.1-4.9-2014.09 - Linaro GCC 4.9-2014.09) 2.24.0.20140829
Linaro 2014.09 Some NFS steps

  

## To do any real kernel hacking or development you must use a serial cable.

    I bought one from adafruit and have it connected to the chip uart pins. I use minicom or now screen.

In no case will I try to help get your host nfs server up. Especially on
non-Linux systems and virtual machines, I don't want to deal with it.

But having a NFS based rootfs is great. You copy (untar) a buildroot
built rootfs to your tftpboot directory (which I also export as a NFS
directory). Then without breaking your ubi-based flash system you can
boot quickly into a network based system. So if you want to add an app,
you just cross-build it and copy it into your host based filesystem --
and then it is already in your running CHIP system.

I did have to tweak things in both buildroot and linux menuconfigs. For
instance, I abandoned the usb serial gadget and substituted a g\_ether
gadget in the linux config. This causes host ethernet interface setup
pains (which again I don't want to go into), but the cool thing is the
usb cable magically transforms itself into ethernet - Very helpful in
development. Another reason why you need a serial connection to chip -
for now you lose the usb cable serial.

Then I had to update my uboot:

``` 
=> pri

baudrate=115200
boot_a_script=load ${devtype} ${devnum}:${bootpart} ${scriptaddr} ${prefix}${script}; source ${scriptaddr}
boot_extlinux=sysboot ${devtype} ${devnum}:${bootpart} any ${scriptaddr} ${prefix}extlinux/extlinux.conf
boot_prefixes=/ /boot/
boot_script_dhcp=boot.scr.uimg
boot_scripts=boot.scr.uimg boot.scr
boot_targets=fel usb0 pxe dhcp
bootargs=root=ubi0:rootfs rootfstype=ubifs rw earlyprintk ubi.mtd=4
bootcmd=if test -n ${fel_booted} && test -n ${scriptaddr}; then echo (FEL boot); source ${scriptaddr}; fi; mtdparts; ubi part UBI; ubifsmount ubi0:rootfs; ubifsload $fdt_addr_r /boot/sun5i-r8-chip.dtb; ubifsload $kernel_addr_r /boot/zImage; bootz $kernel_addr_r - $fdt_addr_r
bootcmd_dhcp=usb start; if dhcp ${scriptaddr} ${boot_script_dhcp}; then source ${scriptaddr}; fi
bootcmd_fel=if test -n ${fel_booted} && test -n ${scriptaddr}; then echo '(FEL boot)'; source ${scriptaddr}; fi
bootcmd_pxe=usb start; dhcp; if pxe get; then pxe boot; fi
bootcmd_usb0=setenv devnum 0; run usb_boot
bootdelay=2
bootm_size=0xa000000
console=ttyS0,115200
distro_bootcmd=for target in ${boot_targets}; do run bootcmd_${target}; done
ethact=usb_ether
ethaddr=02:8a:00:c1:e0:5a
fdt_addr_r=0x43000000
fdtfile=sun5i-r8-chip.dtb
fel_booted=1
fileaddr=42000000
filesize=370d60
g_ether.dev_addr=de:ad:be:af:00:01
g_ether.host_addr=de:ad:be:af:00:00
ip=192.168.3.190:192.168.3.11::255.255.255.0:chip:usb0:none
ipaddr=192.168.3.190
kernel_addr_r=0x42000000
mtdids=nand0=sunxi-nand.0
mtdparts=mtdparts=sunxi-nand.0:4m(spl),4m(spl-backup),4m(uboot),4m(env),-(UBI)
nfs_bootcmd=run nfsloadkernel ; run nfsdtload ; run nfsargs ; bootz $kernel_addr_r - $fdt_addr_r
nfsargs=setenv bootargs console=${console} root=/dev/nfs rw rootfstype=nfs g_ether.dev_addr=${g_ether.dev_addr} g_ether.host_addr=${g_ether.host_addr} ip=${ip} nfsroot=${serverip}:${nfsroot} rootwait
nfsdtload=tftp $fdt_addr_r ${tftproot}/boot/sun5i-r8-chip.dtb
nfsloadkernel=tftp $kernel_addr_r ${tftproot}/boot/zImage
nfsroot=/tftpboot/ch1/
preboot=usb start
pxefile_addr_r=0x43200000
ramdisk_addr_r=0x43300000
scan_dev_for_boot=echo Scanning ${devtype} ${devnum}:${bootpart}...; for prefix in ${boot_prefixes}; do run scan_dev_for_extlinux; run scan_dev_for_scripts; done
scan_dev_for_boot_part=part list ${devtype} ${devnum} -bootable devplist; env exists devplist || setenv devplist 1; for bootpart in ${devplist}; do if fstype ${devtype} ${devnum}:${bootpart} bootfstype; then run scan_dev_for_boot; fi; done
scan_dev_for_extlinux=if test -e ${devtype} ${devnum}:${bootpart} ${prefix}extlinux/extlinux.conf; then echo Found ${prefix}extlinux/extlinux.conf; run boot_extlinux; echo SCRIPT FAILED: continuing...; fi
scan_dev_for_scripts=for script in ${boot_scripts}; do if test -e ${devtype} ${devnum}:${bootpart} ${prefix}${script}; then echo Found U-Boot script ${prefix}${script}; run boot_a_script; echo SCRIPT FAILED: continuing...; fi; done
scriptaddr=0x43100000
serial#=1625428a00c1e05a
serverip=192.168.3.11
splashpos=m,m
stderr=serial
stdin=serial,usbkbd
stdout=serial
tftproot=ch1
usb_boot=usb start; if usb dev ${devnum}; then setenv devtype usb; run scan_dev_for_boot_part; fi
usbnet_devaddr=de:ad:be:af:00:01
video-mode=sunxi:640x480-24@60,monitor=composite-ntsc,overscan_x=40,overscan_y=20

Environment size: 3372/4194300 bytes
=>

```

So see the nfs stuff for what I added. To boot the nfs system, break the
startup in uboot by pressing a key. Then type:

``` 
   run nfs_bootcmd
```

And being a buildroot system it will boot and shutdown very fast,
especially compared with Debian, still sitting in your flash.

  

## Secret - if you want to boot another linux system

If you really wanted to, you can unpack any rootfs into your nfs root
dir tree. Then you could debug say an new kernel running an existing
filesystem like say Debian. You can have either or both the kernel and
the rootfs on the nfs, and the other out of flash. It just takes uboot
configuration setup.





