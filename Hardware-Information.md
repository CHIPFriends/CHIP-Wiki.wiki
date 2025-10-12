| :warning: Broken Links Ahead! |
|:----------------------------------------------|
|This Wiki page is under construction. Feel free to contribute ([[Guidelines]]), fix broken links, restore images, update no longer valid statements, etc and help bring the CHIP wiki back to life. Let's revive the [archived CHIP wiki](https://web.archive.org/web/20201112031913/http://www.chip-community.org/index.php/Main_Page) and make it editable again. When all broken links and all other issues with this page are fixed, this header should be removed.|


(source: https://web.archive.org/web/20201111221144/http://www.chip-community.org/index.php/Hardware\_Information)



















# Hardware Information





















  
CHIP is often used in embedded applications where it interacts with the
outside world via sensors and controls via specialized communications
buses (I2C, SPI) and via General Purpose Input/Output lines (GPIO).

  





## Contents



  - [1
    Diodes](#Diodes)
  - [2
    AXP209](#AXP209)
  - [3
    Flash](#Flash)
  - [4
    GPIO](#GPIO)
  - [5 I2C
    Bus](#I2C_Bus)
  - [6 SPI
    Bus](#SPI_Bus)
  - [7
    UARTs](#UARTs)
      - [7.1 UART
        1](#UART_1)
      - [7.2 UART
        2](#UART_2)
  - [8 Pin
    overview](#Pin_overview)



  

## Diodes

There was a question about the voltage levels needed by a relay module,
which is designed for 5V, as it relates to CHIP's GPIOs, which are based
on 3.3V. There are some circumstances where interfacing a 5V peripheral
to a 3.3V GPIO can lead to damage to CHIP. [The
answer](https://web.archive.org/web/20201111221144/https://bbs.nextthing.co/t/how-to-have-chip-control-a-relay-module/9009/23?u=fordsfords)
led to a somewhat in-depth description of diodes.

  

## AXP209

The AXP209 power controller is described in the page
[AXP209](/web/20201111221144/http://www.chip-community.org/index.php/AXP209 "AXP209").

  

## Flash

CHIP uses flash memory, based on NAND technology, as a solid-state hard
disk. See
[Flash](/web/20201111221144/http://www.chip-community.org/index.php/Flash "Flash")
for more information.

  

## GPIO

GPIO lines are single-bit input/output connections that can interface
the CHIP board to external devices. These "GPIO lines" are sometimes
referred to as "GPIO pins", a reference to the "pins" of an integrated
circuit chip.

There are multiple classes of GPIO lines:

  - CSI - GPIO lines handled directly by CHIP's CPU.
  - XIO - Expanded GPIO lines handled by a [PCF8574A
    device](https://web.archive.org/web/20201111221144/http://www.ti.com/lit/ds/symlink/pcf8574a.pdf),
    connected to the CPU via I2C bus.
  - ...

For detailed information on the usage of GPIO lines, see [GPIO
Info](/web/20201111221144/http://www.chip-community.org/index.php/GPIO_Info "GPIO Info").

  

## I2C Bus

The I2C bus (pronounced "eye-squared-see bus") is a simple serial
communications bus that connects CHIP's main CPU to various peripheral
devices. Some of those devices are on the CHIP board itself, like the
PCF8574A GPIO expansion device. In addition, the I2C bus is made
available on CHIP's headers for connection to off-board devices, like
temperature sensors, etc.

Using the NTC-provided image with Linux 4.4.13-ntc-mlc the i2c buses
appear as follows:

    - /dev/i2c0: not exposed, has axp209 PMIC
    - /dev/i2c1: TWI1 on U13 pins 9&11
    - /dev/i2c2: TWI2 on U14 pins 25&26, has pcf8574 I/O expander

## SPI Bus

The SPI bus is a simple serial communications bus that connects CHIP's
main CPU to various peripheral devices.

Using the NTC-provided image with Linux 4.4.13-ntc-mlc there is one SPI
bus available as /dev/spi32766.0. To enable the bus, add the following
lines into /etc/rc.local (before the exit 0 statement) and reboot.

    mkdir -p /sys/kernel/config/device-tree/overlays/spi
    cat /lib/firmware/nextthingco/chip/sample-spi.dtbo > /sys/kernel/config/device-tree/overlays/spi/dtbo

Pins:

    - CS:  U14_27
    - CLK:  U14_28
    - MOSI: U14_29
    - MISO: U14_30

(Credit for these instructions:
[https://bbs.nextthing.co/t/second-serial-port/4163/83](https://web.archive.org/web/20201111221144/https://bbs.nextthing.co/t/second-serial-port/4163/83))

## UARTs

CHIP has two uarts exposed on the U13/U14 connectors.

### UART 1

Uart1 on U14 is used for the linux console and is also used by uboot. It
shows up as /dev/ttyS0 and has a getty process running on it and is best
left as-is, unless you really need it. To disable getty so you can use
it for other purposes run:

    sudo systemctl stop serial-getty@ttyS0.service

The TX pin outputs 3.3V.

The RX pin is 5V-tolerant.

### UART 2

Uart2 on U13 shows up as /dev/ttyS1 but some magic is still needed to
make it work. The forum message to peruse is:
[https://bbs.nextthing.co/t/second-serial-port/4163/70](https://web.archive.org/web/20201111221144/https://bbs.nextthing.co/t/second-serial-port/4163/70)
with details showing up earlier in the thread. (The info is a bit
scattered and needs to be summarized here, ideally with a DTBO.)
(Update: the thread can be read in the wayback machine starting at
[https://web.archive.org/web/20180918215705/https://bbs.nextthing.co/t/second-serial-port/4163/7](https://web.archive.org/web/20201111221144/https://web.archive.org/web/20180918215705/https://bbs.nextthing.co/t/second-serial-port/4163/7))

## Pin overview

The table below shows the extended functionality of all CHIP's pins. The
pins are ordered to represent the actual pinout of the 2 connectors: the
middle columns (4th and 5th) are like a top view of the connector.
Columns to the left decribe the left pins, columns to the right describe
the pins on the right hand side of the connector. I'm sure you get the
picture.

Information in the table is:

  - Name: the name of the pin given by NTC and printed on the connector
    block
  - Description: all functions that pin is capable of
  - R8 pin: the name of the actual R8 processor pin to which this pin is
    connected.
  - GPIO: the GPIO line name for the pin, when three numbers are shown
    (e.g. 408/1016/1013) they refer to



``` 
  kernel 4.3/4.4.11/4.4.13 respectively.
```

Thanks to [Stuart's
post](https://web.archive.org/web/20201111221144/https://bbs.nextthing.co/t/some-extra-pinout-docs/219)
and [xtacocorex's
post](https://web.archive.org/web/20201111221144/https://bbs.nextthing.co/t/solved-gpio-pin-numbers/2931)

The U13-connector:

| GPIO | R8 pin |                      Description |      Name | Pin | Pin | Name              | Description                        | R8 pin | GPIO |
| ---: | -----: | -------------------------------: | --------: | --: | :-- | :---------------- | :--------------------------------- | :----- | :--- |
|      |        |                           Ground |       GND |   1 | 2   | CHG-IN or ACIN-5V | 5V input                           |        |      |
|      |        |                        5V output |    VCC-5V |   3 | 4   | GND               | Ground                             |        |      |
|      |        |                      3.3V output |    VCC3V3 |   5 | 6   | TS                | Analogue temperature sensor input  |        |      |
|      |        |                      1.8V output |   VCC-1V8 |   7 | 8   | VBAT-EXT          | LIPO battery                       |        |      |
|   48 |     E2 |           PB16 (I/O) / TWI1\_SDA |  TWI1-SDA |   9 | 10  | PWRON             | Power button (pull to GND on push) |        |      |
|   47 |     C9 |           PB15 (I/O) / TWI1\_SCK |  TWI1-SCK |  11 | 12  | GND               | Ground                             |        |      |
|      |     B2 |         Touch Panel ADC input X1 |        X1 |  13 | 14  | X2                | Touch Panel ADC input X2           | B3     |      |
|      |     B1 |         Touch Panel ADC input Y1 |        Y1 |  15 | 16  | Y2                | Touch Panel ADC input Y2           | A2     |      |
|   98 |    F12 |  PD2 (I/O) / LCD\_D2 / UART2\_TX |    LCD-D2 |  17 | 18  | PWM0              | PB2 (I/O) / PWM / EINT16           | A7     | 34   |
|  100 |    G11 | PD4 (I/O) / LCD\_D4 / UART2\_CTS |    LCD-D4 |  19 | 20  | LCD-D3            | PD3 (I/O) / LCD\_D3 / UART2\_RX    | D16    | 99   |
|  102 |     H9 |              PD6 (I/O) / LCD\_D6 |    LCD-D6 |  21 | 22  | LCD-D5            | PD5 (I/O) / LCD\_D5 / UART2\_RTS   | E16    | 101  |
|  106 |    C16 |            PD10 (I/O) / LCD\_D10 |   LCD-D10 |  23 | 24  | LCD-D7            | PD7 (I/O) / LCD\_D7                | H13    | 103  |
|  108 |    E12 |            PD12 (I/O) / LCD\_D12 |   LCD-D12 |  25 | 26  | LCD-D11           | PD11 (I/O) / LCD\_D11              | G10    | 107  |
|  110 |    B16 |            PD14 (I/O) / LCD\_D14 |   LCD-D14 |  27 | 28  | LCD-D13           | PD13 (I/O) / LCD\_D13              | H5     | 109  |
|  114 |    E11 |            PD18 (I/O) / LCD\_D18 |   LCD-D18 |  29 | 30  | LCD-D15           | PD15 (I/O) / LCD\_D15              | E5     | 111  |
|  116 |    D12 |            PD20 (I/O) / LCD\_D20 |   LCD-D20 |  31 | 32  | LCD-D19           | PD19 (I/O) / LCD\_D19              | D6     | 115  |
|  118 |    D11 |            PD22 (I/O) / LCD\_D22 |   LCD-D22 |  33 | 34  | LCD-D21           | PD21 (I/O) / LCD\_D21              | B15    | 117  |
|  120 |     B9 |            PD24 (I/O) / LCD\_CLK |   LCD-CLK |  35 | 36  | LCD-D23           | PD23 (I/O) / LCD\_D23              | B14    | 119  |
|  123 |     D5 |          PD27 (I/O) / LCD\_VSYNC | LCD-VSYNC |  37 | 38  | LCD-HSYNC         | PD26 (I/O) / LCD\_HSYNC            | B8     | 122  |
|      |        |                           Ground |       GND |  39 | 40  | LCD-DE            | PD25 (I/O) / LCD\_DE               | H8     | 121  |

  

The U14-connector:

|          GPIO | R8 pin |                                        Description |     Name | Pin | Pin | Name     | Description                                        | R8 pin | GPIO          |
| ------------: | -----: | -------------------------------------------------: | -------: | --: | :-- | :------- | :------------------------------------------------- | :----- | :------------ |
|               |        |                                             Ground |      GND |   1 | 2   | VCC-5V   | 5V output                                          |        |               |
|           195 |    H15 |                      PG3 (I/O) / UART1\_TX / EINT3 | UART1-TX |   3 | 4   | HPL      | Headphone Left channel output                      | A4     |               |
|           196 |     G9 |                      PG4 (I/O) / UART1\_RX / EINT4 | UART1-RX |   5 | 6   | HPCOM    | Headphone amplifier output                         | A5     |               |
|               |    E15 |                                Boot Mode selection |      FEL |   7 | 8   | HPR      | Headphone Right channel output                     | A6     |               |
|               |        |                                        3.3V output |  VCC-3V3 |   9 | 10  | MICM     | Microphone ground                                  |        |               |
|               |    B13 |                           Low resolution ADC input |    LRADC |  11 | 12  | MICIN1   | microphone input                                   | B5     |               |
| 408/1016/1013 |        |                                    General 0 (I/O) |   XIO-P0 |  13 | 14  | XIO-P1   | General 1 (I/O)                                    |        | 409/1017/1014 |
| 410/1018/1015 |        |                                    General 2 (I/O) |   XIO-P2 |  15 | 16  | XIO-P3   | General 3 (I/O)                                    |        | 411/1019/1016 |
| 412/1020/1017 |        |                                    General 4 (I/O) |   XIO-P4 |  17 | 18  | XIO-P5   | General 5 (I/O)                                    |        | 413/1021/1018 |
| 414/1022/1019 |        |                                    General 6 (I/O) |   XIO-P6 |  19 | 20  | XIO-P7   | General 7 (I/O)                                    |        | 415/1023/1020 |
|               |        |                                             Ground |      GND |  21 | 22  | GND      | Ground                                             |        |               |
|           193 |    H14 |                        PG1 (I) / GPS\_SIGN / EINT1 | AP-EINT1 |  23 | 24  | AP-EINT3 | PB3 (I/O) / IR\_TX / EINT17                        | F16    | 35            |
|            50 |    H12 |                             PB18 (I/O) / TWI2\_SDA | TWI2-SDA |  25 | 26  | TWI2-SCK | PB17 (I/O) / TWI2\_SCK                             | H10    | 49            |
|           128 |     H3 | PE0 (I) / CSI\_PCLK / TS\_CLK / SPI2\_SCO / EINT14 |   CSIPCK |  27 | 28  | CSICK    | PE1 (I) / CSI\_MCLK / TS\_ERR / SPI2\_CLK / EINT15 | C8     | 129           |
|           130 |     H6 |       PE2 (I) / CSI\_HSYNC / TS\_SYNC / SPI2\_MOSI | CSIHSYNC |  29 | 30  | CSIVSYNC | PE3 (I/O) / CSI\_VSYNC / TS\_DVLD / SPI2\_MISO     | A9     | 131           |
|           132 |     C2 |            PE4 (I/O) / CSI\_D0 / TS\_D0 / SDC2\_D0 |    CSID0 |  31 | 32  | CSID1    | PE5 (I/O) / CSI\_D1 / TS\_D1/ SDC2\_D1             | C7     | 133           |
|           134 |     D1 |            PE6 (I/O) / CSI\_D2 / TS\_D2 / SDC2\_D2 |    CSID2 |  33 | 34  | CSID3    | PE7 (I/O) / CSI\_D3 / TS\_D3 / SDC2\_D3            | C5     | 135           |
|           136 |     H7 |           PE8 (I/O) / CSI\_D4 / TS\_D4 / SDC2\_CMD |    CSID4 |  35 | 36  | CSID5    | PE9 (I/O) / CSI\_D5 / TS\_D5 / SDC2\_CLK           | B10    | 137           |
|           138 |     D2 |          PE10 (I/O) / CSI\_D6 / TS\_D6 / UART1\_TX |    CSID6 |  37 | 38  | CSID7    | PE11 (I/O) / CSI\_D7 / TS\_D7 / UART1\_RX          | D7     | 139           |
|               |        |                                             Ground |      GND |  39 | 40  | GND      | Ground                                             |        |               |





