| :warning: Broken Links Ahead! |
|:----------------------------------------------|
|This Wiki page is under construction. Feel free to contribute ([[Guidelines]]), fix broken links, restore images, update no longer valid statements, etc and help bring the CHIP wiki back to life. Let's revive the [archived CHIP wiki](https://web.archive.org/web/20201112031913/http://www.chip-community.org/index.php/Main_Page) and make it editable again. When all broken links and all other issues with this page are fixed, this header should be removed.|


















# How-To Build Just One Kernel Module





















There should be no need to build a kernel from scratch when all that's
missing are some kernel modules. This guide is intended to describe how
to build the missing kernel modules and load them into the existing
kernel.

This guide was prepared using Ubuntu 14.04. Other distros will require
slight modifications.

Most of the steps are the same as described in
[Compile\_the\_Linux\_kernel\_for\_CHIP](/web/20180422004641/http://www.chip-community.org/index.php/Compile_the_Linux_kernel_for_CHIP "Compile the Linux kernel for CHIP")





## Contents



  - [1 Install
    Prerequisites](#Install_Prerequisites)
  - [2 Check out
    kernel source](#Check_out_kernel_source)
  - [3 Copy NTC
    kernel config and run menuconfig to enable the module you
    want](#Copy_NTC_kernel_config_and_run_menuconfig_to_enable_the_module_you_want)
  - [4 Compile the
    kernel](#Compile_the_kernel)
  - [5 Copy and
    load the kernel module](#Copy_and_load_the_kernel_module)



#### Install Prerequisites

    apt-get install git build-essential fakeroot kernel-package zlib1g-dev libncurses5-dev lzop
    apt-get install gcc-arm-linux-gnueabihf binutils-arm-linux-gnueabihf

#### Check out kernel source

Check out the

    git clone --single-branch --branch debian/4.4.11-ntc-1 --depth 1 https://github.com/NextThingCo/CHIP-linux.git

Update: to get the exact 4.4.13-ntc-mlc kernel with its config you
should instead:

    wget https://github.com/NextThingCo/CHIP-linux/archive/debian/4.4.13-ntc-mlc.zip
    unzip 4.4.13-ntc-mlc.zip
    cd CHIP-linux-debian-4.4.13-ntc-mlc
    sed -i -- 's/EXTRAVERSION =/EXTRAVERSION=-ntc-mlc/' Makefile

The skip the scp in the following step.

#### Copy NTC kernel config and run menuconfig to enable the module you want

    cd CHIP-linux
    scp mychip:/boot/config-4.4.11-ntc .config
    make ARCH=arm CROSS_COMPILE=/usr/bin/arm-linux-gnueabihf- menuconfig

Do *not* add a kernel build suffix\!

Enable the module you're looking for to be built as loadable module,
i.e. an \[M\]. As an example, I enabled the w1\_therm module (Dallas
1-Wire temperatue sensor support), which is found in menuconfig in
"device drivers \> Dallas 1-wire support \> 1-wire slaves \> Thermal
family implementation"

#### Compile the kernel

You're just gonna use one module but I don't think there's an easy trick
to just compile on module.

    make ARCH=arm CROSS_COMPILE=/usr/bin/arm-linux-gnueabihf- LOCALVERSION=-ntc -j 9

Install the modules into /tmp/lib so you can grab them from there to
copy to chip:

    make ARCH=arm CROSS_COMPILE=/usr/bin/arm-linux-gnueabihf- INSTALL_MOD_PATH=/tmp modules modules_install

#### Copy and load the kernel module

As an example, using the w1\_therm module, copy to chip:

    scp /tmp/lib/modules/4.4.11-ntc/kernel/drivers/w1/slaves/w1_therm.ko chip:/tmp

and then on chip put it in the right place:

    sudo cp /tmp/w1_therm.ko /lib/modules/4.4.11-ntc/kernel/drivers/w1/slaves/

To load the module you need to rebuild the dependencies and load it:

    sudo depmod
    sudo modprobe -v w1_therm

Oops, in this case the modprobe hangs and a ctrl-C shows an error is
dmesg:

    sysfs: cannot create duplicate filename '/devices/w1_bus_master1/28-00000131945b'

which is that the w1\_therm device driver doesn't like to be started
after the temperature sensor has already been discovered. But other than
that the device driver seems to work\!

Once you're sure your module works you can tell linux to load it at boot
time:

    echo w1_therm >>/etc/modules





