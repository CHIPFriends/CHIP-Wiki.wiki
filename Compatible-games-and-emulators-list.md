| :warning: Broken Links Ahead! |
|:----------------------------------------------|
|This Wiki page is under construction. Feel free to contribute ([[Guidelines]]), fix broken links, restore images, update no longer valid statements, etc and help bring the CHIP wiki back to life. Let's revive the [archived CHIP wiki](https://web.archive.org/web/20201112031913/http://www.chip-community.org/index.php/Main_Page) and make it editable again. When all broken links and all other issues with this page are fixed, this header should be removed.|


(source: https://web.archive.org/web/20200223215305/http://www.chip-community.org:80/index.php/Compatible\_games\_and\_emulators\_list)



















# Compatible games and emulators list





















  





## Contents



  - [1 Legend (like
    on map)](#Legend_.28like_on_map.29)
      - [1.1
        Categories:](#Categories:)
          - [1.1.1
            Screen
            compatibility:](#Screen_compatibility:)
  - [2 Q\&A (a.k.a.
    F.A.Q.)](#Q.26A_.28a.k.a._F.A.Q..29)
  - [3 Game
    list](#Game_list)



## Legend (like on map)

### Categories:

  - Compatible



    Works with no issues

  - Works



    works good, could be better

  - incompatible



    Doesn't work yet for one reason or another.

  - Needs GPU Drivers



    most of 3D games and some of 2D need hardware acceleration for fast work, but now we are still waiting for driver. They may work, but not at playable FPS (like Warzone2100)

#### Screen compatibility:

  - Works with PocketCHIP Screen (composite and DIP too)



  - through composite (DIP too)



  - only through DIP

## Q\&A (a.k.a. F.A.Q.)

Q: How can I download these games?

A: After every game you can see Terminal commands or a link to
instructions. If it is apt-get you have to open terminal and do the
folowing

``` 
 sudo apt install foo
```

An example of this would be.

``` 
 sudo apt install nethack-console
```

# Game list

[*Sil*](https://web.archive.org/web/20200223215305/http://www.amirrorclear.net/flowers/game/sil/)
Compatible

Download source
[*Here*](https://web.archive.org/web/20200223215305/http://www.amirrorclear.net/flowers/game/sil/Sil-130-src.zip)

Extract

edit Makefile.std

    sudo nano Sil/src/Makefile.std

comment out the "standard" block and uncomment CFLAGS and LIBS in the
curses only "Compile for Linux" variation block.

    make -f Makefile.std install

run with ./sil from Sil main folder.

[*Omega*](https://web.archive.org/web/20200223215305/https://sourceforge.net/projects/omega-roguelike/)
Compatible

Download last stable source
[*Here*](https://web.archive.org/web/20200223215305/http://www.alcyone.com/binaries/omega/omega-0.80.2-src.tar.gz)

Extract and run make

[*Brogue*](https://web.archive.org/web/20200223215305/https://sites.google.com/site/broguegame/)
Compatible

Download a Linux version (with source)
[*Here*](https://web.archive.org/web/20200223215305/https://sites.google.com/site/broguegame/brogue-1.7.4-linux-i386.tbz2)

Extract it

From Brogue's folder run

    sudo nano Makefile

and change -march=i586 to -march=armv7:

    bin/brogue : ${DEPENDENCIES} ${BROGUEFILES}
    $(CC) -O2 -march=armv7 -o bin/brogue ${BROGUEFILES} ${LIBRARIES} -Wl,-rpath,.

To make it fit a 96x34 terminal window (PocketChip's with a 5x8 font),
from your Brogue folder run

    sudo nano src/brogue/Rogue.h

look for the COLS defenition and change it from 100 to 96\!

then

    make curses

[*Moria*](https://web.archive.org/web/20200223215305/http://www.remarque.org/~grabiner/moria.html)
Compatible

``` 
 sudo apt install moria 
```

[*Angband*](https://web.archive.org/web/20200223215305/http://rephial.org/)
Compatible

See
[*This*](https://web.archive.org/web/20200223215305/https://bbs.nextthing.co/t/angband-4-0-5-arm-binaries-ncurses-only-for-chip/)
Post for Build

[*Gearhead 1*](https://web.archive.org/web/20200223215305/http://www.gearheadrpg.com/)
Compatible

Download Freepascal
[*Here*](https://web.archive.org/web/20200223215305/http://www.freepascal.org/download.var)

Extract and install with sudo sh install.sh

Download Gearhead source
[*Here*](https://web.archive.org/web/20200223215305/https://github.com/jwvhewitt/gearhead-1/archive/v1.302.tar.gz)

Extract and compile with

    fpc gharena

[*Dwarf
Fortress*](https://web.archive.org/web/20200223215305/http://www.bay12games.com/dwarves/)
Not Native

(Thank you @kainxkitsune for explaining this to me\!)

To play Dwarf Fortress you have to SSH Dwarf Fortress from a host
computer to do that you will need to:

Set your OSX/Linux host computer's DF/data/init/init.txt as follows:
\[PRINT\_MODE:TEXT\], \[INTRO:NO\]

If you're running rxvt-unicode on PC and it's not installed on your
host, add the following line to PC's \~/.bashrc: export TERM='Linux'

SSH into your host, find DF's directory and run ./df

FUN\!\!

[*Nlarn*](https://web.archive.org/web/20200223215305/http://nlarn.sourceforge.net/)
Compatible

Download Source
[*Here*](https://web.archive.org/web/20200223215305/https://sourceforge.net/projects/nlarn/files/nlarn/0.7.2/nlarn-0.7.2.tar.gz)
Extract it Get everything you need to compile it

``` 
 sudo apt install build-essential libglib2.0-dev libncurses5-dev libncursesw5-dev lua5.1 zlib1g-dev pkg-config 
From your NLarn folder, run sudo nano Makefile. Look for the following lines and add -lm to the last one 
(this is to solve a "DSO missing from command line" error I was getting. You may try to skip this step):
# Definitions required regardless of host OS
DEFINES += -DG_DISABLE_DEPRECATED
CFLAGS += -MMD -MP -std=c99 -Wall -Wextra -Werror -Iinc
LDFLAGS += -lz -lm
```

Then just run make

[*Frozen
Depths*](https://web.archive.org/web/20200223215305/http://frozendepths.net/)
Compatible

Native ARM build
[*Here*](https://web.archive.org/web/20200223215305/http://frozendepths.net/FD105ARM.tar.gz)

[*Zangband*](https://web.archive.org/web/20200223215305/http://www.zangband.org/)
Compatible

``` 
 sudo apt install zangband 
```

[*Nethack*](https://web.archive.org/web/20200223215305/http://www.nethack.org/)
Compatible

``` 
 sudo apt install nethack-console 
```

[*Frotz*](https://web.archive.org/web/20200223215305/http://frotz.sourceforge.net/)
Compatible

``` 
 sudo apt install frotz 
```

[*Cataclysm-DDa'*](https://web.archive.org/web/20200223215305/http://en.cataclysmdda.com/)
Compatible

Refer to
[*This*](https://web.archive.org/web/20200223215305/https://bbs.nextthing.co/t/cataclysm-dda-0-c-arm-binaries-for-chip-raspberrypi/7305?u=kainxkitsune)
Link for CHIP Cataclysm-DDA Build

[*FreeCiv*](https://web.archive.org/web/20200223215305/http://freeciv.org/)
Compatible

    sudo apt install freeciv-client-gtk

[*Warzone2100*](https://web.archive.org/web/20200223215305/https://wz2100.net/)
Needs GPU Drivers

    sudo apt install warzone2100 (works with ~0.5 FPS now)

[*DOSBOX*](https://web.archive.org/web/20200223215305/http://www.dosbox.com/)
Compatible

(DOS emulator, good for old PC games)

    sudo apt-get dosbox

[*Pico-8*](https://web.archive.org/web/20200223215305/http://www.lexaloffle.com/pico-8.php)Compatible
- available on C.H.I.P. and pre-installed on Pocket C.H.I.P. :

    sudo apt update && sudo apt install chip-pico-8

[*OpenTTD*](https://web.archive.org/web/20200223215305/https://www.openttd.org/)
Compatible

    sudo apt install openttd

*DOOM* Compatible

    ('cause everything runs DOOM!) - `sudo apt install prboom doom-wad-shareware` | look for [full instruction](http://blog.nextthing.co/customize-the-hell-out-of-your-pocketc-h-i-p-install-doom-give-it-an-icon-on-the-home-screen/#more-753) to get PocketCHIP menu icon 

*Rogue* Compatible

    sudo apt install bsdgames-nonfree
    [setting up](https://bbs.nextthing.co/t/gaming-on-pocket-chip/6827/22?u=qaza)

*Crawl* Compatible

    sudo apt install crawl





