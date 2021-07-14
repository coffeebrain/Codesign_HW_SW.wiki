Un árbol de dispositivo es una estuctura de datos que describe los componentes de hardware de un sistema para que el kernel del sistema operativo los conozca y maneje. Entre estos está la CPU, memorias, buses de datos y periféricos. Con estos datos el mismo kernel puede soportar muchas variaciones de hardware. Esta característica es muy útil cuando el hardware es sintetizado en una FPGA.

# Generador de árboles de dispositivos (Device Tree Generator Tool)

El generador de árboles de dispositivos es un parte de Altera SoC EDS y es usado para crear árboles de dispositivos para sistemas SoC que contiene diseños de FPGA designs creados usando Qsys. El árbol de dispositivo generado describe los periféricos del HPS, Soft IP de la FPGA seleccionados y también periféricos que son dependientes de la tarjeta.


The Device Tree Generator (sopc2dts) is an Open Source Java program initially used by the NIOS community to create Device Trees for Linux running on NIOS II processors.

# Relevant Links
* [[Video] Tutorial: Device Tree (DTS), Linux Board Bring-up and Kernel Version Changing](https://www.youtube.com/watch?v=N6IW7JJQASc&t=1403s)
* [GSRD v15.1 - Device Tree Generator](https://rocketboards.org/foswiki/Documentation/GSRDV151DeviceTreeGenerator)