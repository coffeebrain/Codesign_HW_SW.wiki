In order to work with the DE0 Nano SoC development board from you host computer is important to configure your ambient.

# Software configuration

To work in the codesign process the following programs are required:
  * [Quartus Prime Lite 19.1.0](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1-Quartus-Prime-Lite-19.1.0)
  * [Intel SoC FPGA Embedded Development Suite](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.2-Intel-SoC-FPGA-Embedded-Development-Suite)

# Hardware configuration

## Prerequisites
  * DE0 Nano SoC development board.
  * Micro SD card with at least 8 GB.
  * Ethernet router.
  * Host computer.
  * Ethernet cable.

## Connection

1. Insert microSD in the DE0 Nano SoC.
2. Connect the board to the router as shown above and connect your host computer (by ethernet cable or WiFi).
![Ethernet _Setup](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.1_Ambient_Configuration/Ethernet%20_Setup.png)
3. Plug the power supply adapter to the DE0 Nano SoC
4. Plug in the adapter to the wall.


# Cross compilers
To have a better and efficient environment to work cross compilation plays an importante role for embedded design.

## Linario Toolchain

gcc-linaro-6.5.0-2018.12-x86_64_arm-linux-gnueabihf

## Linux Kernel

Linux 4.9.78-ltsi

## Root File System (rootfs)
Ubuntu was chosen as the Root File System to work with, although other options as Angstrom.

ubuntu-18.04.3-minimal-armhf-2020-02-10
[Ubuntu 18.04.3 - Minimal armhf - 2020-02-10](https://rcn-ee.com/rootfs/eewiki/minfs/ubuntu-18.04.3-minimal-armhf-2020-02-10.tar.xz)