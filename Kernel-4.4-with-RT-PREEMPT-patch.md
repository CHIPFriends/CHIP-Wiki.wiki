| :warning: Broken Links Ahead! |
|:----------------------------------------------|
|This Wiki page is under construction. Feel free to contribute ([[Guidelines]]), fix broken links, restore images, update no longer valid statements, etc and help bring the CHIP wiki back to life. Let's revive the [archived CHIP wiki](https://web.archive.org/web/20201112031913/http://www.chip-community.org/index.php/Main_Page) and make it editable again. When all broken links and all other issues with this page are fixed, this header should be removed.|


















# Kernel 4.4 with RT PREEMPT patch





















This guide is based on information at
[http://machinekoder.com/machinekit-on-the-c-h-i-p-9-computer](https://web.archive.org/web/20200208060944/http://machinekoder.com/machinekit-on-the-c-h-i-p-9-computer)
by machinekoder and only contains the extra steps that are needed beyond
"normal" kernel compilation.

### Apply RT PREEMPT patch

You need to patch the Linux kernel with the PREEMPT\_RT patch. The patch
can be found at kernel.org. I used the 4.4.12 patch since there is no
patch exactly matching the 4.4.11 kernel.

    wget https://www.kernel.org/pub/linux/kernel/projects/rt/4.4/older/patch-4.4.12-rt20.patch.gz
    cat patch-4.4.12-rt20.patch.gz | patch -p1

### Run menuconfig

Next you need to run menuconfig:

    make ARCH=arm CROSS_COMPILE=/usr/bin/arm-linux-gnueabihf- menuconfig

In the kernel configuration enable the following settings

  - CONFIG\_PREEMPT\_RT\_FULL: Kernel Features \> Preemption Model \>
    Fully Preemptible Kernel (RT)
  - Enable HIGH\_RES\_TIMERS: General Setup \> Timers subsystem \> High
    Resolution Timer Support (already enabled)
  - add a local version suffix: General setup \> Local version – append
    to kernel release

Note that a -rt20 suffix will be appended as well, so if your suffix is
-tve the kernel version will be 4.4.11-rt20-tve and your modules will
need to be copied to /lib/modules/4.4.11-rt20-tve.

Compile as usual...

### Compile RT8723BS Wifi module with RT PREEEMT patch

The Wifi driver is compiled as described in the other how-to, except
that after applying the debian patches the following change must be made
to add a -Wno-error=incompatible-pointer-types compiler flag:

    sed '16aEXTRA_CFLAGS += Wno-error=incompatible-pointer-types' -i Makefile





