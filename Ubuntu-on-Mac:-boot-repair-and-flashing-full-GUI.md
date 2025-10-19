We Mac users have two problems:

1. The Mac boot repair tool doesn't work on some versions of MacOS, and the Linux version doesn't work on Mac's Vagrant VM.
2. The flashing tool can't load the original full GUI CHIP OS (the "fast" mode is needed, but doesn't work on Mac's Vagrant VM).

However, it is possible to create a bootable memory stick with Ubuntu Linux on it. Mac users can boot from the stick and successfully run the boot repair and download the full GUI CHIP OS. But it is a rather painful exercise, so you had better really want to.  :-)

Many thanks to Quackers's [Ubuntu forum post](http://ubuntuforums.org/showthread.php?t=2174630). Also thanks to [Technocration](https://www.youtube.com/channel/UCvcfM72ddndpKcqIBU2t60A) for putting up [this video tutorial](https://www.youtube.com/watch?v=MpwrrQ36yqM) which filled a few holes. Also HUGE thanks to CHIP forum user jeknotts for [his post](https://web.archive.org/web/20200217082634/https://bbs.nextthing.co/t/flash-chip-using-ubuntu-on-usb/2401). And, of course, thanks to Google for making all this information findable (albeit frustratingly so).

One of the challenges is that the common (easy) way to make a bootable Ubuntu memory stick has one significant drawback: it is non-persistent. I.e. if you boot to the stick and download stuff, it will be lost when you shut down. There is just too much stuff that needs to be installed; it just isn't reasonable for it to be a one-shot deal. Fortunately, it is possible to make a persistent bootable Ubuntu stick, it's just more complicated and time-consuming.

# Mac Steps
These steps are performed while booted to the Mac. Most commands should be entered on a terminal window shell prompt.

- Download [syslinux](https://www.kernel.org/pub/linux/utils/boot/syslinux/), which contains low-level boot code. Scroll down and get the latest version in ".tar.gz" format. I used "syslinux-6.03.tar.gz".
Once downloaded, open a terminal windowm and unpack syslinux:
```
mkdir Ubuntu
cd Ubuntu
tar xzf ~/Downloads/syslinux-6.03.tar.gz
```

- Download [UNetbootin](http://unetbootin.github.io/), which is one of several possible methods for downloading and copying a Linux ISO onto a device. It makes it easy to do the persistence. Unpack it into your folder:
```
unzip ~/Downloads/unetbootin-mac-613.zip
```

- Download [64-bit Ubuntu](http://www.ubuntu.com/download/desktop). Don't take the LTS version, scroll down and get the latest. It's a bit over 1 GB, so be patient. Move it to your folder:
```
mv ~/Downloads/ubuntu-15.10-desktop-amd64.iso .
```
- Insert a 8+ GB USB stick and erase it using Mac "Disk Utility" (run Launchpad and type "disk").
    - Select the USB device. Note that each device is followed by one or more indented entries. Select the outer-most un-indented entry. Use the displayed size to make sure you're selecting the right device!
    - Select the "Erase" tab.
    - Set format to "MS-DOS (FAT)"
    - Give it a short name (I used SDF_UBUNTU).
    - Click "Erase..." and "Erase". Takes less than a minute.
    - exit Disk Utility.
- Using terminal window, determine the device name of the stick:
```
diskutil list
```
It is very important you get this right! Look for the short name you entered above. The device name will be in the form "/dev/diskN" where "N" is a number. Mine showed up as:

```
/dev/disk1
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *16.0 GB    disk1
   1:                 DOS_FAT_32 SDF_UBUNTU              16.0 GB    disk1s1
                                 ^^^^^^^^^^
```
So my stick's device name is "/dev/disk1", but yours might be different. If you get this wrong in subsequent commands, you could damage your Mac's operating system! I'll use "/dev/diskN" in the commands below; substitute the proper number for "N".

- Tell Mac OS to dismount the stick. But don't remove it! Leave it in the USB socket.
```
diskutil unmountDisk /dev/diskN
```
Edit the Master Boot Record (MBR) on the stick. You must do it as the super user, so use the "sudo" command, which will prompt for your Mac password.
```
sudo fdisk -e /dev/diskN
```
It will complain about not being able to open an MBR file. This is expected. Also note that it leaves you in the "fdisk" command and prompts you with "fdisk: 1>". So the next few commands are actually subcommands to "fdisk".

- Select partition 1:
```
f 1
```
- Tell "fdisk" that you want to write the MBR:
```
write
```
- Exit the "fdisk" command:
```
exit
```
- Mac OS likes to re-mount devices after you do things to them, so dismount it again. As before, leave the stick in the USB socket.
```
diskutil unmountDisk /dev/diskN
```
Find the MBR file from the syslinux folder:
```
find syslinux* -name mbr.bin
```
It may find several; find the one that is "bios". Mine was "syslinux-6.03/bios/mbr/mbr.bin".

- Write the MBR file:
```
sudo dd conv=notrunc bs=440 count=1 if=syslinux-6.03/bios/mbr/mbr.bin of=/dev/diskN
```
It should report 440 bytes transferred.

- Launch unetbootin:
```
open .
```
This brings up finder for your folder. You should see "unetbootin" displayed with an icon. Control-click or right-click and select "open". If you double-click it probably won't let you run the program due to its being written by an "unidentified developer". Manually selecting "open" still displays that error, but allows you to click "open" again. Then I got "osa script wants to make changes. Type your password to allow this." Ugh, I hate that. But a bit of googling set my mind somewhat at ease, so I went ahead and did it. Note that the unetbootin window doesn't always force itself to the forefront, so you may have to look for it.

- Since we've already downloaded the Ubuntu ISO, you can ignore the upper part. Instead do this:
  - Select "Diskimage"
  - Make sure "ISO" is to the right.
  - Click "..." button,
  - Navigate to the Ubuntu ISO file.
  - Enter number of megabytes used to preserve files across reboots. I entered 4096 (4G). An early experiment used 1024, but ran out of space.
  - Make sure the right device name is there (it might be suffixed with "s1").
  - Click "OK".
This will take a while. Go get a nice cup of tea.

- When it completes, UNetBootin says that the USB device will not boot off a Mac. This would be true if we hadn't done all the previous steps, but we did. Click "exit".
- Using the finder window, select your USB drive and navigate to "boot" -> "grub".
- Control-click or right-click "grub.cfg", select "Open with..." and select "TextEdit.app"
- A little ways down, you'll see:
```
menuentry "Try Ubuntu without installing" {
	set gfxpayload=keep
	linux	/casper/vmlinuz.efi  file=/cdrom/preseed/ubuntu.seed boot=casper quiet splash ---
```
On the "linux" line, add the word persistent before the "quiet", resulting in:

```
menuentry "Try Ubuntu without installing" {
	set gfxpayload=keep
	linux	/casper/vmlinuz.efi  file=/cdrom/preseed/ubuntu.seed boot=casper persistent quiet splash ---
```
- Quit textedit, saving the file. It might warn you that it won't be able to recover previous versions. Ignore this and exit.
- Shut down your Mac (power off).
**You now have a bootable memory stick!** We're about half done.  :-)

# Ubuntu Steps
- With the stick in the USB, turn on the Mac and immediately press and hold the "option" key. Keep it held down until the boot device selection screen comes up. There should be 3 devices shown.
- On my system, the USB device shows up once with the name "EFI Boot". Use the right/left arrows to select it and hit return. This runs the first stage of Ubuntu boot.
- You will be presented with several boot choices. Make sure "Try Ubuntu without installing" is selected and hit return. Ubuntu should boot up to the GUI.
- Exit the keyboard shortcuts window.
- Click the WIFI icon in the upper toolbar and join your network. Use FireFox to verify that you can access the Internet.
- If you don't see any network available, it may be that you need to install or activate your network driver: click Settings -> Software & Updates -> Additional drivers and activate the network driver there (typically Broadcom B43)
- Click the time-of-day in the upper toolbar and select "Time & Date Settings".
  - Click your location on the world map to set your timezone. A city in your timezone should display and the time should be correct.
  - Close the time settings window.
- Click on the "gear" icon in the upper left and select "System settings". Select "brightness and lock". Change "screen off" to "never". Exit the "brightness and lock" window.
- Click the swirl button (upper left, below "Ubuntu desktop" title) to bring up the search tool. Type "term". Click the "terminal" icon. This starts a terminal window with a shell prompt.
- In the terminal, make this Ubuntu able to run 32-bit programs:
```
sudo dpkg --add-architecture i386
```
Update software.
```
sudo add-apt-repository universe
sudo apt-get update
```
The update will return several errors, but they don't seem to matter for our purposes.

- Install needed software.
```
sudo apt-get install gcc-multilib screen
sudo apt-get install u-boot-tools android-tools-fastboot git build-essential
sudo apt-get install curl android-tools-fsutils libusb-1.0-0-dev
git clone https://github.com/Project-chip-crumbs/sunxi-tools
cd sunxi-tools
make
sudo rm -f /usr/local/bin/fel
sudo ln -s $PWD/fel /usr/local/bin/fel
cd ..
git clone https://github.com/Project-chip-crumbs/CHIP-tools
wget http://opensource.nextthing.co/chip-boot-repair.deb
```
- install the boot repair program.
  - Click the file cabinet button on the left. This brings up a file window. Double-click the "chip-boot-repair.deb" program.
  - This brings up the Ubuntu software center window. It takes it a minute or two to get ready.
  - Click "Install" button (on right).
  - Exit the Ubuntu software center.
  - Exit the file window.
- Prepare CHIP.
  - Connect a jumper (e.g. thin paper clip) between GND and FEL.
  - Plug CHIP into the Ubuntu Mac.
  - Wait 10 seconds.
- Repair CHIP's boot code. From the terminal:
```
sudo chip-boot-repair
```
This will print quite a number of Gtk warnings (unable to locate theme engine), and then the boot repair window will appear. It will be ugly; the errors on the terminal are related to the ugliness. But we don't care about beauty, we just want it to work.

- Click "repair". It will take a couple of minutes, and should succeed.
- When the repair program is done, wait 3 minutes to let the flashing complete. Unplug CHIP from Ubuntu Mac. Exit the boot repair program.
**YOUR CHIP SHOULD BE REPAIRED!**

- Now let's flash the full GUI CHIP OS.
  - Make sure the jumper is still connecting GND and FEL.
  - Plug CHIP into the Ubuntu Mac.
  - Wait 10 seconds.
- From terminal:
```
cd CHIP-tools
sudo ./chip-update-firmware.sh -d -b stable-gui -f
```
- When the flash program is done, wait 5 minutes to let the flashing complete. Unplug CHIP from Ubuntu Mac and disconnect the GND/FEL jumper.
- Click the gear (upper right) and select "shutdown".
**YOUR CHIP SHOULD BE FLASHED!**

# GUI Test
- Connect a TV to CHIP's composite video. Connect a powered hub to CHIP's USB. Connect a keyboard and mouse to the powered hub. Connect power to CHIP's micro USB.
Bootup message should scroll on TV. Finally, the CHIP GUI should appear. [Connect to WIFI](https://chipfriends.github.io/docs/chip.html#connect-to-wifi). Browse to [https://bbs.nextthing.co](https://web.archive.org/web/20200217082634/https://bbs.nextthing.co/) and tell everybody in all upper-case, "IT'S ALIVE!!!". Laugh maniacally at the awesome power your $9 bought.

# Next Steps
You should look at [[Care and Feeding]].

Also, keep the memory stick around. You may want to return your chip to factory CHIP OS. Or you may want to get an updated OS from NTC.