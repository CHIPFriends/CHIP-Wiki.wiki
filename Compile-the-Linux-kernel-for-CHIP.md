| :warning: Broken Links Ahead! |
|:----------------------------------------------|
|This Wiki page is under construction. Feel free to contribute ([[Guidelines]]), fix broken links, restore images, update no longer valid statements, etc and help bring the CHIP wiki back to life. Let's revive the [archived CHIP wiki](https://web.archive.org/web/20201112031913/http://www.chip-community.org/index.php/Main_Page) and make it editable again. When all broken links and all other issues with this page are fixed, this header should be removed.|


















# Compile the Linux kernel for CHIP

























## Contents



  - [1 Build the
    CHIP-linux kernel](#Build_the_CHIP-linux_kernel)
      - [1.1
        Prerequisites](#Prerequisites)
      - [1.2 Build
        the kernel](#Build_the_kernel)
      - [1.3 Build
        the RTL8723BS out-of-tree
        module](#Build_the_RTL8723BS_out-of-tree_module)
  - [2 Move
    everything to the CHIP](#Move_everything_to_the_CHIP)
  - [3 Test your
    new kernel](#Test_your_new_kernel)
      - [3.1
        Cleaning up after a failed
        test](#Cleaning_up_after_a_failed_test)
  - [4 Generate an
    initrd](#Generate_an_initrd)
  - [5 Make your
    new kernel the default](#Make_your_new_kernel_the_default)
  - [6 My config
    file](#My_config_file)
      - [6.1 ... if
        you want to test my
        kernel](#..._if_you_want_to_test_my_kernel)
  - [7 Docker image
    for build environment](#Docker_image_for_build_environment)



## Build the CHIP-linux kernel

### Prerequisites

You'll need a number of packages. I don't know if this list is complete.
It you are used to compiling kernels you already have all what you need.

    apt-get install git build-essential fakeroot kernel-package zlib1g-dev
    libncurses5-dev lzop

You'll need the cross compiling toolchain.

    apt-get install gcc-arm-linux-gnueabihf binutils-arm-linux-gnueabihf

### Build the kernel

Create a directory for the Git repository clones and build outputs. From
here onward, this will be referred to as the workspace.

Checkout NTC's Debian Linux kernel.

    mkdir /path/to/workspace
    cd /path/to/workspace
    export WORKSPACE=$(pwd)
    git clone --single-branch --branch debian/4.4.13-ntc-mlc
    https://github.com/NextThingCo/CHIP-linux.git

Copy the kernel config file `/boot/config-4.4.13-ntc-mlc` from your CHIP
to `.config` in the kernel source-tree.

Configure the kernel:

    make ARCH=arm CROSS_COMPILE=/usr/bin/arm-linux-gnueabihf- menuconfig

IMPORTANT: add a local version suffix. Follow the menus:

``` 
    General setup  --->
    () Local version - append to kernel release
```

my personal suffix is rd235.

You may want to pass through the menus and add a lot of modules. (As a
first experiment I suggest to compile the same standard configuration
and test if everything is stable, then in a second time I'd add the
modules).

Now it is possible to compile the kernel. The parameter -j should be set
to the number of cores of your computer + 1. I have an 8-core (4 real
cores + 4 hyperthreads), so I use 9.

    make -j9 ARCH=arm CROSS_COMPILE=/usr/bin/arm-linux-gnueabihf-

Now install the modules

    make ARCH=arm CROSS_COMPILE=/usr/bin/arm-linux-gnueabihf-
    INSTALL_MOD_PATH=$WORKSPACE modules_install

This will install modules in `$WORKSPACE/lib` (just to have a fake
hierarchy to be copied to the CHIP).

### Build the RTL8723BS out-of-tree module

Everything is provided by the CHIP-linux tree but the RTL8723BS module.
This is a bit harder.

Clone the repository.

    cd $WORKSPACE
    git clone --single-branch --branch debian
    https://github.com/NextThingCo/RTL8723BS.git

Apply debian patches:

    for i in debian/patches/0*; do  echo $i; patch -p 1 <$i ; done

Compile the module:

    make -j9 CONFIG_PLATFORM_ARM_SUNxI=y ARCH=arm \
    CROSS_COMPILE=/usr/bin/arm-linux-gnueabihf- -C $WORKSPACE/CHIP-linux/ M=$PWD \
    CONFIG_RTL8723BS=m INSTALL_MOD_PATH=$WORKSPACE
    make -j9 CONFIG_PLATFORM_ARM_SUNxI=y ARCH=arm \
    CROSS_COMPILE=/usr/bin/arm-linux-gnueabihf- -C $WORKSPACE/CHIP-linux/ M=$PWD \
    CONFIG_RTL8723BS=m INSTALL_MOD_PATH=$WORKSPACE modules_install

This will install modules and firmware into `$WORKSPACE/lib`

## Move everything to the CHIP

It is a jigsaw-puzzle.

Don't forget to remove the symlinks to build and source in `lib/`
because `[s]cp -r` follows symlinks and you'll end up with a huge amount
of unnecessary data to transfer, overfilling your CHIP:

    unlink lib/modules/4.4.13rd235+/build
    unlink lib/modules/4.4.13rd235+/source

| workspace source location       | destination on CHIP           |
| ------------------------------- | ----------------------------- |
| CHIP-linux/arch/arm/boot/zImage | /boot/vmlinuz-4.4.13rd235+    |
| CHIP-linux/.config              | /boot/config-4.4.13rd235+     |
| CHIP-linux/System.map           | /boot/System.map-4.4.13rd235+ |
| lib/modules/4.4.13rd235+        | /lib/modules/4.4.13rd235+     |
| lib/firmware                    | /lib/firmware/4.4.13rd235+    |

## Test your new kernel

See [this previous
howto](/web/20200131021821/http://www.chip-community.org/index.php/Chip9$_U-Boot:_how_to_test_a_new_kernel_\(in_a_safe_way\) "Chip9$ U-Boot: how to test a new kernel (in a safe way)")
by
[Renzo](/web/20200131021821/http://www.chip-community.org/index.php/User:Renzo "User:Renzo")
for details on how to boot your new kernel temporarily. The short
version is as follows.

At the U-Boot prompt, enter `editenv bootcmd` and change the part that
reads `for path in ${bootpaths}; do run boot_$path; done` to `run
boot_noinitrd`. You need to do this because we have not generated an
initrd for the new kernel, and the CHIP's U-Boot configuration (at time
of writing, 21:31, 23 July 2016 (CDT)) tries to boot with an initrd.

Next, enter `editenv boot_noinitrd` and change the path to the kernel
image `/boot/zImage` to `/boot/vmlinuz-4.4.13rd235+`.

Finally, run `boot` to boot with your changes

### Cleaning up after a failed test

In case you want to delete your kernel on chip:

    rm -rf /boot/vmlinuz-4.4.13rd235+ /boot/config-4.4.13rd/boot235+
    boot/System.map-4.4.13rd235+ /lib/modules/4.4.13rd235+ /lib/firmware/4.4.13rd235+

## Generate an initrd

When you are confident enough to use your new kernel as the default one,
you will need to build an initrd.

    /usr/sbin/mkinitramfs -o initrd.img-$(uname -r) $(uname -r)
    mkimage -A arm -T ramdisk -C none -n uInitrd-$(uname -r) -d initrd.img-$(uname
    -r) initrd.uimage-$(uname -r)

(The `-n` argument is optional. See the mkimage manpage for details.)
You should now have the files `initrd.img-4.4.13rd235+` and
`initrd.uimage-4.4.13rd235+`. Copy both of these to `/boot/`.

**Note:** if you are building the initrd for a kernel other than the one
you are presently running, simply replace all occurrences of `$(uname
-r)` with the kernel-release string of the kernel for which you want to
generate an initrd. In this case it is "4.4.13rd235+", so if you wanted
to generate the initrd for the new kernel while running the stock NTC
kernel, the above commands would instead be as follows.

    /usr/sbin/mkinitramfs -o initrd.img-4.4.13rd235+ 4.4.13rd235+
    mkimage -A arm -T ramdisk -C none -n uInitrd-4.4.13rd235+ -d
    initrd.img-4.4.13rd235+ initrd.uimage-4.4.13rd235+

## Make your new kernel the default

Finally, set up the following symbolic links so that the files U-Boot
bootstraps will point to your new kernel and initrd.

| source                           | symlink             |
| -------------------------------- | ------------------- |
| /boot/vmlinuz-4.4.13rd235+       | /boot/zImage        |
| /boot/initrd.uimage-4.4.13rd235+ | /boot/initrd.uimage |

## My config file

This is a config file providing about 1300 modules. Among the others
support for NAT for IPV4, all USB-gadget submodules, USB dongles for
networking and multimedia.
[config-4.3.0rd235+](https://web.archive.org/web/20200131021821/http://www.raspibo.org/renzo/config-4.3.3rd235+)

### ... if you want to test my kernel

**THIS IS AN EXPERIMENTAL KERNEL. TRY IT AT YOUR OWN RISK\!**

    cd /tmp
    wget http://www.raspibo.org/renzo/chiplinux4.3.0rd235+.tgz
    cd /
    sudo tar zxf /tmp/chiplinux4.3.0rd235+.tgz

Now if you have a USB console cable you can test my kernel as explained
above.

Otherwise it is possible to set my kernel as the default kernel:
**Warning: in this way if chip does not boot you need a USB console
cable to** reboot using /boot/zImage.bak (or you must reflash chip)

    sudo cp /boot/vmlinuz-4.3.0rd235+ /boot/zImage

If you want to revert back to NTC provided kernel:

    sudo cp /boot/zImage.bak /boot/zImage

## Docker image for build environment

I recently build some docker images with the environment to build a
kernel. The images are based on Ubuntu 16.04LTS and include all the
build environment and the git repo for kernel 4.3 and 4.4.11 Just run
the image of choice as instructed to prompt for \`menuconfig\` and build
a custom kernel.

the github project is here:

[https://github.com/yorele/chip-linux-cc](https://web.archive.org/web/20200131021821/https://github.com/yorele/chip-linux-cc)

and the images are on DockerHub:

[https://hub.docker.com/r/eleroy/chip-linux-cc/](https://web.archive.org/web/20200131021821/https://hub.docker.com/r/eleroy/chip-linux-cc/)

If you made changes to the code, you should mount the source in place of
the CHIP-linux repo to build your own kernel.





