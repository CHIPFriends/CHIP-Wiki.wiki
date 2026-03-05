
I wanted to use one of my old Arduino 16\*2 LCD screens. Normally you
need to wire each individual pins to your controller. But there are some
really cheap I²C extension boards available.

<img src="https://github.com/CHIPFriends/CHIP-Wiki/blob/main/imgs/800px-YwRobot_front.jpg" width="300"/> 
<img src="https://github.com/CHIPFriends/CHIP-Wiki/blob/main/imgs/800px-YwRobot_back.jpeg" width="300"/> 

## Connect your I²C stuff to the I²C-2 bus line

As I flashed my CHIP with OS4.4 headless the I²C-1 bus is not free. So
you need to connect your I²C stuff to the I²C-2 bus line.

```
# i2cdetect -y 2
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- 27 -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- UU -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

## wire-plan:

```

     CHIP U14                   i2c-Device

    1    GND     ----------------- GND
    2   VCC-5V   ----------------- 5V
    25 TWI2-SDA  ----------------- SDA
    26 TWI2-SCK  ----------------- SCL

```

## Use multiple devices on one I²C line

27 is the address of this module. UU should be the AXP209 but there is
also something similar on the I²C-0 line. But nevertheless you can
use multiple devices on one I²C line.

To get it working I used this python2.7 files:
[https://github.com/sweetpi/python-i2c-lcd](https://github.com/sweetpi/python-i2c-lcd)

Before you can use these files you need to install python..

## Installation

```

sudo apt-get update
sudo apt-get install build-essential python-pip python-dev python-smbfs git vim
git clone https://github.com/sweetpi/python-i2c-lcd
cd python-i2c-lcd
vim lcddriver.py
```

## Modify lcddriver.py

Congratulations\! You are trapped in vim.. We need to change here a line
and I thought it would be useful to learn a bit vim ;)

VIM-Part:

    move with the arrow keys to the line that says:

    # I2C bus
    BUS = 1

    move right to the "1"
    press the key  for insert
    delete the 1 like you would do in any normal editor
    replace it with a 2
    press

    enter: ":wq" +  //this will close the editor and safe your changes

okay you managed the complicate part\! If you want to make sure your
changes are applied-\>

    less lcddriver.py
    press  // to exit the viewer

    sudo python display.py "hello world~it's CHIP!"

Now you should see your Input. You can check out the display.py again
with less or vim and change it how you want it to. Right now it's
reading the command line argument 1 (that's why we need to use the "" to
only send 1 string as argument) and is cutting it at the '\~' into the 2
different lines\!

## CHIP as a Clock

the datetime.py from the git is broken, here is the fixed one\! Great
use of CHIP as a Clock\! btw the modules costs only around \~2-3$ china
shipped

    from lcddriver import lcd
    from time import time
    from time import sleep
    from datetime import datetime

    lcd = lcd()

    while True:
      dateString = datetime.now().strftime('%b %d %y')
      timeString = datetime.now().strftime('%H:%M:%S')
      lcd.display_string(dateString, 1)
      lcd.display_string(timeString, 2)
      sleep(1)

have fun\!
\~mrlowalowa