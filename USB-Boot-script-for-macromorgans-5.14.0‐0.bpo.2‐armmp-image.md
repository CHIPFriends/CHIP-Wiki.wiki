USB Boot script for macromorgans 5.14.0-0.bpo.2-armmp image (boot.txt => /boot/boot.scr)

Convert the below boot.txt file contents writing the output to /boot/boot.scr using the following command

```
sudo mkimage -T script -n 'PocketCHIP USB Boot script for macromorgans 5.14.0-0.bpo.2-armmp image' -d boot.txt boot.scr
```

# boot.scr (boot.txt)

```
# flash-kernel: bootscr.chip
#
if test -z "${fk_kvers}"; then
   setenv fk_kvers '5.14.0-0.bpo.2-armmp'
fi

gpio clear PB4
setenv extension_overlay_addr ${fdtoverlay_addr_r}
setenv extension_overlay_cmd 'load ${device} ${partition} ${fdtoverlay_addr_r} /boot/overlays/${fk_kvers}/${extension_overlay_name}'

setenv extension_apply_cmd 'fdt addr ${fdt_addr_r}; fdt resize; extension apply all'
if test -z "${device}"; then setenv device "${devtype}"; fi
if test -z "${partition}${distro_bootpart}"; then setenv partition "${devnum}:${bootpart}"; fi
if test -z "${partition}"; then setenv partition "${devnum}:${distro_bootpart}"; fi
if test -n "${console}"; then
  setenv bootargs "${bootargs} console=${console}"
fi
setenv bootargs ubi.mtd=3 root=/dev/sda${distro_bootpart} rw rootfstype=ext4 rootwait cmdlinepart.mtdparts=1c03000.nand-controller:0x400000(SPL)ro,0x400000(SPL.backup)ro,0x400000(U-Boot)ro,-(rootfs)slc ${bootargs} splash plymouth.ignore-serial-consoles      fbcon=map:1

if test -z "${image_locations}"; then
   setenv image_locations ${prefix}
fi
if test -z "${image_locations}"; then
   setenv image_locations /boot/ /
fi
if test -n "${fdtfile}"; then
   setenv fdtpath dtbs/${fk_kvers}/${fdtfile}
else
   setenv fdtpath dtb-${fk_kvers}
fi
for pathprefix in ${image_locations}
do
  load ${device} ${partition} ${fdt_addr_r} ${pathprefix}${fdtpath}; run extension_apply_cmd
  if test -e ${device} ${partition} ${pathprefix}vmlinuz-${fk_kvers}
  then
    load ${device} ${partition} ${kernel_addr_r} ${pathprefix}vmlinuz-${fk_kvers} \
    && load ${device} ${partition} ${ramdisk_addr_r} ${pathprefix}initrd.img-${fk_kvers} \
    && echo "Booting Debian ${fk_kvers} from ${device} ${partition}..." \
    && gpio set PB4 \
    && bootz ${kernel_addr_r} ${ramdisk_addr_r}:${filesize} ${fdt_addr_r}
  fi
done
```