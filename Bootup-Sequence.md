This information was taken from [this message board post](https://web.archive.org/web/20200207232105/https://bbs.nextthing.co/t/u-boot-for-this-board/3276/7).

On reset (or power up), CHIP does the following:

1. The main CPU starts executing the BootROM. BootROM code is vendor dependent, and is not open source. CHIP's BootROM is supplied by Allwinner, the vendor of the main CPU.

2. BootROM first checks the "FEL" input line. If it is grounded, BootROM goes to into "FEL" mode, which uses CHIP's microUSB to accept a download from a remote computer (e.g. laptop). This is used to "flash" the CHIP.

3. Assuming the "FEL" input line is open, BootROM checks various sectors of the onboard FLASH memory and attempts to load "SPL", a stage-one bootloader. On CHIP, this is part of the [U-BOOT package](http://www.denx.de/wiki/U-Boot), which is open-source. If BootROM cannot successfully load SPL, it goes into "FEL" mode.

4. If SPL is successfully loaded, BootROM executes it. SPL does basic hardware initialization and attempts to load the full stage-two bootloader, which is the main part of U-Boot.

5. If U-Boot is successfully loaded, SPL executes it. U-Boot does in-depth hardware initilaization and loads the Linux kernel and device tree blob from FLASH.

6. Linux is successfully loaded, U-Boot gives Linux some boot instructions, and executes Linux. Linux goes through its own initialization.

For more detailed information, see [https://linux-sunxi.org/Boot_Process](https://linux-sunxi.org/Boot_Process)