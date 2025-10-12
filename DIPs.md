| :warning: Broken Links Ahead! |
|:----------------------------------------------|
|This Wiki page is under construction. Feel free to contribute ([[Guidelines]]), fix broken links, restore images, update no longer valid statements, etc and help bring the CHIP wiki back to life. Let's revive the [archived CHIP wiki](https://web.archive.org/web/20201112031913/http://www.chip-community.org/index.php/Main_Page) and make it editable again. When all broken links and all other issues with this page are fixed, this header should be removed.|


(source: https://web.archive.org/web/20200223215508/http://www.chip-community.org:80/index.php/DIPs)



















# DIPs





















What are good with chips? Why dips, of course\!

In the case of CHIP, a DIP is a circuit board designed to fit on top of
the CHIP computer (other communities use terms "shields", "hats",
"plates", and "capes") and provide expanded capabilities.

  

| DIP                   | Provider | AtMega328P | PWM | Motors | DCDC Power Supply | USB Hub | Prototype Area | Relay | HDMI | VGA | LEDs | USB Soundcard | Wired Ethernet |
| --------------------- | -------- | ---------- | --- | ------ | ----------------- | ------- | -------------- | ----- | ---- | --- | ---- | ------------- | -------------- |
| HDMI                  | NTC      |            |     |        |                   |         |                |       | x    |     |      |               |                |
| VGA                   | NTC      |            |     |        |                   |         |                |       |      | x   |      |               |                |
| Salsa                 | JKW      | x          | x   | x      |                   |         |                |       |      |     |      |               |                |
| Salsa II              | JKW      | x          | x   | x      | x                 |         |                |       |      |     |      |               |                |
| Queso                 | JKW      |            |     |        | x                 | x       |                |       |      |     |      |               |                |
| Onion                 | JKW      |            |     |        |                   |         | x              | x     |      |     |      |               |                |
| Spinache 1 | JKW      |            |     |        |                   |         |                |       |      |     | 38   |               |                |
| Guacamole             | JKW      |            |     |        |                   |         |                |       |      |     |      | x             |                |
| Humus2     | JKW      |            |     |        |                   |         |                |       |      |     |      |               | x              |
| Protoboard            | WBOX     |            |     |        |                   |         |                |       |      |     |      |               |                |

1 - Requires a driver board like the Salsa II  
2 - Sometimes spelled "**Hummus**"

  

## Commercial DIPs

Since CHIP is still very young, the only commercially available DIPs
were from NTC itself but have since been discontinued:

  - HDMI adapter - to get higher-resolution graphical output compatible
    with HDMI displays. NOTE: CHIP does not supply digital sound, so
    this HDMI adapter is not able to supply the sound signal to your
    HDMI display. I don't know if this is available for immediate
    delivery.



  - VGA adapter - to get VGA-compiatible graphical output. I don't know
    if it improves resolution over the composite video output. I don't
    know if this is available for immediate delivery.

  

## Community DIPs

These devices are often not available for off-the-shelf purchase,
although you might be able to work something out with the designer.

  - [Tzatziki
    DIP](https://web.archive.org/web/20200223215508/https://bbs.nextthing.co/t/gpio-sd-card-reader/4536/150)
    - A micro SD card extension to add more storage



  - [Salsa
    DIP](https://web.archive.org/web/20200223215508/https://bbs.nextthing.co/t/salsa-dip-for-c-h-i-p-i2c-arduino-ws2812-pwm-motor/1597?u=fordsfords)
    - 8-bit Arduino-compatible co-processor board, intended to execute
    real time user code. Read
    [this](https://web.archive.org/web/20200223215508/http://koljawindeler.github.io/CHIP_SALSA/)
    or see [JKW's
    post](https://web.archive.org/web/20200223215508/https://bbs.nextthing.co/t/chips-and-dips-a-list/3283/2?u=fordsfords)
    for all its features.



  - [Queso
    DIP](https://web.archive.org/web/20200223215508/https://bbs.nextthing.co/t/queso-dip-a-hyper-active-usb-hub/3136?u=fordsfords)
    - a USB expander and power regulator. The power regulator provides
    power for the DIP, the CHIP, and a lot of current for each of the
    (up to) 4 expansion USB connectors.



  - [Onion
    DIP](https://web.archive.org/web/20200223215508/http://koljawindeler.github.io/CHIP_ONION/)
    - a prototyping board with some goodies built onto it. Intended for
    experimentation.



  - [Spinache
    DIP](https://web.archive.org/web/20200223215508/https://bbs.nextthing.co/t/chips-and-dips-a-list/3283/24?u=xtacocorex)
    - 38 LED display



  - [Guacamole
    DIP](https://web.archive.org/web/20200223215508/https://bbs.nextthing.co/t/chips-and-dips-a-list/3283/24?u=xtacocorex)
    - USB Sound Card



  - [Humus
    DIP](https://web.archive.org/web/20200223215508/https://bbs.nextthing.co/t/ethernet-shield-humus-dip/3516?u=fordsfords)
    - Wired Ethernet Card



  - [Protoboard
    DIP](https://web.archive.org/web/20200223215508/http://wickerbox.net/dip-protoboard/)
    - bare protoboard with stacking and non-stacking options by
    Wickerbox and OSH Park



  - [Crumb
    DIP](https://web.archive.org/web/20200223215508/https://bbs.nextthing.co/t/chip-crumb-the-small-thing-that-is-big/3745)
    - A build-it-youself USB power source adapter that does not use a
    USB port



  - [T-Bone
    DIP](https://web.archive.org/web/20200223215508/https://bbs.nextthing.co/t/t-chip-breadboard-adapter/3743/9)
    - A T-shaped bread board adapter.



  - [Ziffy
    DIP](https://web.archive.org/web/20200223215508/https://bbs.nextthing.co/t/a-touchscreen-dip-some-liquid-crystal-dip/8893)
    - Connect a simple parallel display with this dip to your CHIP, also
    adds micro SD jack (in development)
  - [Parallel RGB LCP
    DIP](https://web.archive.org/web/20200223215508/https://bbs.nextthing.co/t/parallel-rgb-lcd-dip/9220)
    - Connect a simple parallel display with this dip to your CHIP (in
    development)





