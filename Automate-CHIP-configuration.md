| :warning: Broken Links Ahead! |
|:----------------------------------------------|
|This Wiki page is under construction. Feel free to contribute ([[Guidelines]]), fix broken links, restore images, update no longer valid statements, etc and help bring the CHIP wiki back to life. Let's revive the [archived CHIP wiki](https://web.archive.org/web/20201112031913/http://www.chip-community.org/index.php/Main_Page) and make it editable again. When all broken links and all other issues with this page are fixed, this header should be removed.|


(source: https://web.archive.org/web/20200223182419/http://www.chip-community.org:80/index.php/Automate\_CHIP\_configuration)



















# Automate CHIP configuration





















There are times when it is convenient to set up a CHIP in an automatic,
programmatic way. You might be using multiple CHIPs in a project and you
want them all to work the same way, or you'd like to share a particular
configuration of CHIP with others, or maybe you want a way to reset a
CHIP to a known state. This page outlines approaches for doing automated
software installation and configuration of a CHIP.





## Contents



  - [1 Run a script
    after flashing](#Run_a_script_after_flashing)
      - [1.1 How to
        connect with the CHIP to run the
        script?](#How_to_connect_with_the_CHIP_to_run_the_script.3F)
      - [1.2 How to
        get the script to the
        CHIP?](#How_to_get_the_script_to_the_CHIP.3F)
      - [1.3 Do you
        need a network connection for the
        configuration?](#Do_you_need_a_network_connection_for_the_configuration.3F)
  - [2 Prepare a
    custom image to flash with
    Buildroot](#Prepare_a_custom_image_to_flash_with_Buildroot)
  - [3 Other
    options](#Other_options)



## Run a script after flashing

Probably the easiest way to start with automation is to place the setup
steps into a script (such as a bash script) and run that manually after
the CHIP has been flashed.

The following sections discuss some things to consider with this
approach.

### How to connect with the CHIP to run the script?

Options include:

  - Serial over USB
  - Ssh over a wired ethernet connection

See the [section in the CHIP documentation on Headless
CHIP](https://web.archive.org/web/20200223182419/http://docs.getchip.com/chip.html#headless-chip).

### How to get the script to the CHIP?

Options include:

  - Using a USB drive
  - Over a network

### Do you need a network connection for the configuration?

For example, if you are installing software from the internet, you will
need to establish an internet connection.

## Prepare a custom image to flash with Buildroot

Buildroot is a cross-compiling system for making custom Linux operating
system images and may be used with CHIP. For more information on
Buildroot and using it with CHIP, see:

  - [https://buildroot.org/](https://web.archive.org/web/20200223182419/https://buildroot.org/)
  - [http://docs.getchip.com/chip.html\#flash-chip-firmware](https://web.archive.org/web/20200223182419/http://docs.getchip.com/chip.html#flash-chip-firmware)
  - [https://github.com/NextThingCo/CHIP-buildroot](https://web.archive.org/web/20200223182419/https://github.com/NextThingCo/CHIP-buildroot)

**Please note that as of 2016-11-19, there are some issues that need to
be addressed when using CHIP-buildroot. Please see the forum thread
[https://bbs.nextthing.co/t/cli-flashing-help/11766](https://web.archive.org/web/20200223182419/https://bbs.nextthing.co/t/cli-flashing-help/11766)
for more details.**

## Other options

There has been some discussion about the possibility of running a
configuration script as part of the flashing process:

  - [https://bbs.nextthing.co/t/feature-request-inject-init-script-when-flashing/8928](https://web.archive.org/web/20200223182419/https://bbs.nextthing.co/t/feature-request-inject-init-script-when-flashing/8928)





