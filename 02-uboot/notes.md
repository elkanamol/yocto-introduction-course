## the ideas behined the choise and answers:

1.1. Choosed to use with clone specific branch as we going now to build only RPI4. later we can sync and clone rest if we need `git clone --depth=1 --branch v2026.07 https://github.com/u-boot/u-boot.git`

1.2 our architecture is 64bit for getting better support. the deconfig file is `rpi_arm64_defconfig`. 

1.3 we need 64bit cross compiler. so installed per the `doc/build/gcc.rst`instructions. 

1.4 applied with below:
```
make O=build rpi_arm64_defconfig
  HOSTCC  scripts/basic/fixdep
  HOSTCC  scripts/kconfig/conf.o
  YACC    scripts/kconfig/zconf.tab.[ch]
  LEX     scripts/kconfig/zconf.lex.c
  HOSTCC  scripts/kconfig/zconf.tab.o
  HOSTLD  scripts/kconfig/conf
#
# configuration written to .config
#
```

1.5 build with `CROSS_COMPILE=aarch64-linux-gnu- make O=build -j"$(nproc)"`

1.6 `bcm2837-rpi-2-b.dts` per the cpu and arch. 

```
2:elkanam@ThinkPad-E15-G2:~/Documents/yocto_course/rpi4_bin/u-boot$ ../../qemu-11.0.3/qemu-out/usr/local/bin/qemu-system-aarch64 -M raspi4b -kernel u-boot.bin -dtb bcm2711-rpi-4-b.dtb -display none -serial null -serial mon:stdio
qemu-system-aarch64: warning: bcm2711 dtc: brcm,bcm2711-pcie has been disabled!
qemu-system-aarch64: warning: bcm2711 dtc: brcm,bcm2711-rng200 has been disabled!
qemu-system-aarch64: warning: bcm2711 dtc: brcm,bcm2711-thermal has been disabled!
qemu-system-aarch64: warning: bcm2711 dtc: brcm,bcm2711-genet-v5 has been disabled!


U-Boot 2026.07 (Dec 19 2026 - 22:42:50 +0200)

DRAM:  960 MiB
RPI 4 Model B (0xb03115)
Core:  174 devices, 15 uclasses, devicetree: board
MMC:   mmc@7e300000: 0, mmc@7e340000: 1
Loading Environment from FAT... Card did not respond to voltage select! : -110
** Bad device specification mmc 0 **
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   No ethernet found.

starting USB...
USB DWC2
Bus usb@7e980000: 1 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot: 0
```

```
elkanam@ThinkPad-E15-G2:~/Documents/yocto_course$ ll
total 219888
drwxrwxr-x  9 elkanam elkanam      4096 Dec 19 23:17 ./
drwxr-xr-x  4 elkanam elkanam      4096 Dec 18 13:13 ../
drwxr-xr-x  9 elkanam elkanam      4096 Aug 17  2024 aarch64--glibc--stable-2024.05-1/
-rw-rw-r--  1 elkanam elkanam  83754052 Aug 18  2024 aarch64--glibc--stable-2024.05-1.tar.xz
drwxrwxr-x  7 elkanam elkanam      4096 Dec 19 21:50 firmware/
drwxrwxr-x 63 elkanam elkanam      4096 Dec 19 23:22 qemu-11.0.3/
-rw-rw-r--  1 elkanam elkanam 141366336 Dec 19 23:16 qemu.tar.xz
drwxrwxr-x  3 elkanam elkanam      4096 Dec 19 22:52 rpi4_bin/
drwxrwxr-x 27 elkanam elkanam      4096 Dec 19 22:42 u-boot/
drwxrwxr-x  2 elkanam elkanam      4096 Dec 19 22:23 uboot/
drwxrwxr-x  4 elkanam elkanam      4096 Dec 19 22:02 yocto-introduction-course/
```