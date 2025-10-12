| :warning: Broken Links Ahead! |
|:----------------------------------------------|
|This Wiki page is under construction. Feel free to contribute ([[Guidelines]]), fix broken links, restore images, update no longer valid statements, etc and help bring the CHIP wiki back to life. Let's revive the [archived CHIP wiki](https://web.archive.org/web/20201112031913/http://www.chip-community.org/index.php/Main_Page) and make it editable again. When all broken links and all other issues with this page are fixed, this header should be removed.|


(source: https://web.archive.org/web/20200223215609/http://www.chip-community.org:80/index.php/Remote\_Desktop)



















# Remote Desktop





















Methods to log into CHIP over the network.

  





## Contents



  - [1
    SSH](#SSH)
  - [2 X
    Windows](#X_Windows)
  - [3
    VNC](#VNC)
  - [4 Windows
    remote desktop](#Windows_remote_desktop)



  

## SSH

This doesn't really count as "remote desktop" as most people think of
it, but it is the most basic way to log into CHIP over the network. From
a Unix system, enter "ssh CHIP-IP" where "CHIP-IP" is your CHIP's IP
address. For example:

    ssh 10.0.0.20

Don't know your CHIP's IP address? See [Turn it
on](/web/20200223215609/http://www.chip-community.org/index.php/Turn_it_on "Turn it on")
for instruction on how to log in over USB with a laptop, and see the
section "CHIP's IP".

  

## X Windows

When CHIP is loaded with the full GUI OS, it can export individual
application windows to a remote host, or can export its entire desktop.
X11 is the software package and protocol which enables this, and it is
pre-installed; no further configuration is needed on CHIP. Note that X11
can run natively over your network, but most people prefer to tunnel X11
over a secure connection instead. See [this
post](https://web.archive.org/web/20200223215609/https://bbs.nextthing.co/t/need-an-x11-server-for-win7-or-above-vcxsrv-is-based-on-xorg/2882/7?u=fordsfords)
for reasons.

All you need to do is get an X11 server running on your remote host.

For Windows, there is a nice graphical guide
[here](https://web.archive.org/web/20200223215609/https://wiki.utdallas.edu/wiki/display/FAQ/X11+Forwarding+using+Xming+and+PuTTY).
Here are brief instructions:

  - Install and run the xming x windows server for Windows.
  - Install the putty SSH client.
  - Set up a new connection filling in the ip address of your chip and
    in the settings go to Connection-\>SSH-\>X11, check the box for
    Enable X11 forwarding and type in "localhost:0.0" for the X display
    location.
  - Click Session and save.

Now when you connect via SSH you should be able to start an X-Windows
program (xeyes for example) and have it show up on your screen.

  

## VNC

Step by step vnc setup is covered in [this
article](/web/20200223215609/http://www.chip-community.org/index.php/VNC "VNC").

## Windows remote desktop

Simply install xrdp on CHIP.

    sudo apt-get install xrdp

Then you can connect to the CHIP-IP through the remote desktop client.





