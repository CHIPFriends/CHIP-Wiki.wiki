| :warning: Broken Links Ahead! |
|:----------------------------------------------|
|This Wiki page is under construction. Feel free to contribute ([[Guidelines]]), fix broken links, restore images, update no longer valid statements, etc and help bring the CHIP wiki back to life. Let's revive the [archived CHIP wiki](https://web.archive.org/web/20201112031913/http://www.chip-community.org/index.php/Main_Page) and make it editable again. When all broken links and all other issues with this page are fixed, this header should be removed.|


(source: https://web.archive.org/web/20200223182019/http://www.chip-community.org:80/index.php/Software\_Libraries)



















# Software Libraries





















Don't re-invent the wheel, reuse what is already there and focus on your
original idea.





## Contents



  - [1
    libsoc](#libsoc)
  - [2
    CHIP\_IO](#CHIP_IO)



  

## libsoc

A C and Python library that supports multiple embedded boards, including
CHIP\!

  - [Our very own GitHub
    Repository](https://web.archive.org/web/20200223182019/https://github.com/chip-community/libsoc):
    please contribute\!

The *libsoc* files are installed in `/usr/local`. If you are using the
shared library `libsoc.so`, you will need to add `/usr/local/lib` to you
`$LD_LIBRARY_PATH` environment variable.

You will have to run most programs using `sudo` to gain permission to
access the *sysfs* device files. However, *setuid* programs ignore the
`$LD_LIBRARY_PATH` environment variable for security reason. You must
either statically link the `libsoc.a` library, or copy the `libsoc.so.2`
shared library to `/usr/lib`.

## CHIP\_IO

A Python library designed specifically for CHIP.

  - [Github
    Repository](https://web.archive.org/web/20200223182019/https://github.com/xtacocorex/CHIP_IO)





