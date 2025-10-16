| :warning: Broken Links Ahead! |
|:----------------------------------------------|
|This Wiki page is under construction. Feel free to contribute ([[Guidelines]]), fix broken links, restore images, update no longer valid statements, etc and help bring the CHIP wiki back to life. Let's revive the [archived CHIP wiki](https://web.archive.org/web/20201112031913/http://www.chip-community.org/index.php/Main_Page) and make it editable again. When all broken links and all other issues with this page are fixed, this header should be removed.|


















# A new kernel and device tree: rd235a





















  
March 12 2016(renzo)

**THIS IS AN EXPERIMENTAL KERNEL. TRY IT AT YOUR OWN RISK\!**

I have compiled a new kernel: the local tag is *rd235a*. The changelog
with the previous *rd235* includes:

  - loop.ko added
  - device tree patched to support pwm and spi
  - spi code patched (there was a bug, the bus speed was not
    configurable, [thank you
    CapnBry](https://web.archive.org/web/20200214091917/https://bbs.nextthing.co/t/flashing-atmega-chips-over-xio-gpio-spi-with-avrdude/2955/7)).

### ... if you want to test my kernel

    cd /tmp
    wget http://www.raspibo.org/renzo/chiplinux4.3.0rd235a+.tgz
    cd /
    sudo tar zxf /tmp/chiplinux4.3.0rd235a+.tgz

Now if you have a USB console cable you can test my kernel by editing
the bootcmd environment variable:

Stop the boot process and from the uboot prompt type:

    => editenv bootcmd
    edit: if test -n ${fel_booted} && test -n ${scriptaddr}; then echo (FEL boot); source ${scriptaddr}; fi; mtdparts; ubi part UBI; ubifsmount ubi0:rootfs; ubifsload $fdt_addr_r /boot/sun5i-r8-chip.dtb; ubifsload $kernel_addr_r /boot/zImage; bootz $kernel_addr_r - $fdt_addr_r

moving on the string using the arrow keys change

  - sun5i-r8-chip.dtb to sun5i-r8-chip.rd235a.dtb
  - /boot/zImage to vmlinuz-4.3.0rd235a+

the line should appear like the following one:

    edit: if test -n ${fel_booted} && test -n ${scriptaddr}; then echo (FEL boot); source ${scriptaddr}; fi; mtdparts; ubi part UBI; ubifsmount ubi0:rootfs; ubifsload $fdt_addr_r /boot/sun5i-r8-chip.rd235a.dtb; ubifsload $kernel_addr_r /boot/vmlinuz-4.3.0rd235a+; bootz $kernel_addr_r - $fdt_addr_r

now press return and then

    => boot

If you want to use this new kernel as your standard kernel, type in the
following commands:

    sudo cp /boot/vmlinuz-4.3.0rd235+ /boot/zImage
    sudo cp /boot/sun5i-r8-chip.dtb /boot/sun5i-r8-chip.dtb.bak
    sudo cp /boot/sun5i-r8-chip.rd235a.dtb /boot/sun5i-r8-chip.dtb

(please note that if you don't have a console cable, a.k.a. uart cable,
and something goes wrong, I mean chip does not boot, you'll have to
reflash entirely your chip)

If you want to revert back to tha NTC kernel type:

    sudo cp /boot/zImage.bak /boot/zImage
    sudo cp /boot/sun5i-r8-chip.dtb.bak /boot/sun5i-r8-chip.dtb





