El **kit de desarrollo DE0-Nano-SoC** es una tarjeta poderosa, versátil y pequeña, creada por Altera (luego comprada por Intel) el cual viene con los dispositivos necesarios y periféricos para la mayoría de aplicaciones. Como su nombre lo indica, esta tarjeta usa la tecnología de Altera _System-on-Chip (SoC) FPGA_ permitiendo tener un sistema de alta reconfigurabilidad, alto rendimiento y bajo consumo. Para saber más acerca de este kit se puede leer el [nanual de usuario de DE0-Nano-SoC User Manual](https://www.terasic.com.tw/attachment/archive/941/DE0-Nano-SoC_User_manual.pdf). Es importante leer este manual si no se está familiarizado con este tipo de tarjetas. Muchas cosas no serán explicadas en esta guía, esto debido a que ya están bien explicadas en el manual por su fabricante. Las explicaciones en esta guía solo darán una idea general de sus capacidades. Una tarjeta muy similar es la DE10-Nano, esta última, ofrece mayores capacidades (como salida de vídeo, por ejemplo). Para una explicación más profunda se puede leer la [Guía de inicio de DE10 Nano](https://www.terasic.com.tw/cgi-bin/page/archive_download.pl?Language=English&No=1046&FID=1c19d1d50e0ee9b21678e881004f6d81) la cual da información general sobre esta. Para esta guía la tarjeta **DE0-Nano-SoC** será usada, pero muchas de estas partes es probable que también funcionen de manera correcta en la tarjeta DE10-Nano.


![De0-Nano-SoC](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/1_Key_Concepts/1.1_DE0_Nano_SoC/DE0_Nano_SoC_Front.png)

La tarjeta DE0-Nano-SoC se basa en el núcleo centra Cyclone V, que es un dispositivo integrado de bajo consumo y costo, con alta velocidad y ancho de banda que integra un poderoso dispositivo FPGA y un sistema embebido _Dual-Core Cortex-A9 ARM Hard Processor (HPS)_ habilitando su uso en gran cantidad de proyectos distintos. Estos dos dispositivos están conectados internamente usand una interconexión de alto ancho de banda. Para más información sobre este dispositivo referirse al [manual del dispositivo Intel Cyclone V](https://www.intel.co.jp/content/dam/altera-www/global/ja_JP/pdfs/literature/hb/cyclone-v/cyclone5_handbook.pdf), es una guía muy extensa y precisa sobre el dispositivo, que cubre todas las cosas esenciales de este núcleo. También, el [manual de Altera del dispositivo Cyclone V](https://class.ece.uw.edu/371/peckol/doc/DE1_SoC/Datasheet/FPGA/cyclone5_handbook.pdf) explica este de una manera distinta.


## DE0-Nano-SoC Block Diagram

El **kit de desarrollo DE0-Nano-SoC** tiene gran cantidad de dispositivos además del integrado Cyclone V, estos se presentan en el siguiente diagrama de bloques. Que muestra claramente cuales dispositivos están conectados a la FPGA y cuales al HPS. Dentro de estos, resaltan espacialmente las memorias, puerto de entrada y salida, ADC y un acelerómetro.

![Block Diagram](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/1_Key_Concepts/1.1_DE0_Nano_SoC/Diagrama%20de%20bloques%20-%20DE0%20Nano%20SoC%20.png)

---

# Field Programmable Gate Array (FPGA)

An FPGA is a semiconductor Integrated Circuit (IC) which allows the electrical functionality to be reconfigured, these changes occur in the hardware, rather than in software. Its main characteristic is that unlike other types of processors, the circuitry in an FPGA is not hard etched, so it can be constantly reprogrammed. FPGA users benefit from high flexibility, high performance, great integration, low costs. All this in exchange for a more complicated development process, compared to another methods, like processors, GPUs or microcontrollers.

## Hardware in the FPGA

In this Wiki, DE0-Nano-SoC FPGA device will be used, which comes with the following characteristics:
* Altera Cyclone V SE 5CSEMA4U23C6N device
* Serial configuration device EPCS128
* USB Blaster II onboard for programming; JTAG Mode
* 2 push buttons
* 4 slide switches
* 8 green user LEDs
* Three 50MHz clock sources from the clock generator
* Two 40 pin expansion header
* One Arduino Uno R3 expansion header
* One 10 pin Analog input expansion header
* A/D converter, 4 wire SPI interface with FPGA

---

# Hard Processor System (HPS)

The HPS portion of the Cyclone V IC is made up by MicroProcessor Unit (MPU), flash memory controllers, SDRAM L3 Interconnect, on-chip memories, peripherals (support and interface), debug capabilities, and Phase-Locked Loops (PLLs). In the case of the DE0-Nano-SoC, the MPU is an ARM Cortex A9 dual-core processor, featuring two 32-bit CPUs and I/O peripherals accessible from the processor as memory mapped devices. This MPU supports supports symmetric and asymmetrica multiprocessing (SMP and AMP).


## Hardware in the HPS

In this Wiki, DE0-Nano-SoC HPS device will be used, which comes with the following characteristics:
* 925 MHz Dual core ARM Cortex A9 processor
* 1GB DDR3 SDRAM (32-bit data bus)
* 1 Gigabit Ethernet PHY with RJ45 connector
* USB OTG port, USB Micro-AB connector
* Micro SD card socket
* Accelerometer (I2C interface + interrupt)
* UART to USB, USB Mini-B connector
* Warm reset button and cold reset button
* One user button and one user LED
* LTC 2x7 expansion header

***

# DE0-Nano-SoC Development Kit Software Resources

This kit comes with a CD-ROM with basic tools for starting. From this tools the Golden Hardware Reference System (GHRD) will be used. As it a basic system that already has the connections between the FPGA and the HPS in hardware description language. These resources can be found in the following pages.

* [Resources - DE0-Nano-SoC Kit/Atlas-SoC Kit](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=205&No=941&PartNo=4)
* [DE0-Nano-SoC - CD-ROM Downloads](http://download.terasic.com/downloads/cd-rom/de0-nano-soc/)

***

# Relevant Links
### FPGA
* [What is an FPGA? - Intel](https://www.intel.com/content/www/us/en/products/details/fpga/resources/overview.html)
* [FPGA vs. GPU for Deep Learning](https://www.intel.com/content/www/us/en/artificial-intelligence/programmable/fpga-gpu.html)
* [What Is an FPGA and Why Is It a Big Deal?](https://www.prowesscorp.com/what-is-fpga/)
* [Intel® FPGAs & SoC FPGAs](https://www.intel.la/content/www/xl/es/products/details/fpga.html)
* [Dispositivos FPGA Intel® y programables](https://www.intel.la/content/www/xl/es/products/programmable.html)
* [¿Qué es FPGA?](https://academy.bit2me.com/que-es-fpga/)
* [Qué es un FPGA: características y utilidad de este tipo de componente](https://hardzone.es/reportajes/que-es/fpga-caracteristicas-utilidad/)
### HPS
* 
### Cyclone V
* [Cyclone V Device Handbook: Volume 1: Device Interfaces and Integration](https://www.intel.com/content/www/us/en/programmable/documentation/sam1403481100977.html)
### DE0-Nano-Soc
* [Resources - DE0-Nano-SoC Kit/Atlas-SoC Kit](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=205&No=941&PartNo=4)
* [DE0-Nano-SoC - CD-ROM Downloads](http://download.terasic.com/downloads/cd-rom/de0-nano-soc/)
* [Arduino - DE0-NANO-SOC](https://fpgalover.com/component/content/article/17-de0-nano-soc/19-7-arduino-de0-nano-soc?Itemid=101#:~:text=Arduino%20%2D%20DE0%2DNANO%2DSOC&text=El%20proyecto%20FPGArduino%20consiste%20en,o%20MIPS%20grupo%20de%20instrucciones.)
### DE10-Nano
* [DE10-Nano Development Board - RocketBoards](https://rocketboards.org/foswiki/Documentation/DE10NanoDevelopmentBoard)