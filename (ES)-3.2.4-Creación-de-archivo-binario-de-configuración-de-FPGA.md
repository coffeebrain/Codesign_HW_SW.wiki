# Archivos binarios

## ¿Qué son los archivos binarios?
Un archivo binario es una secuencia de 0s y 1s (dígitos binarios) que es guardada en la memoria asociada por un recurso computacional llamado un archivo. Estos no se hacen con la intención de que una persona los entienda, sino por el hardware de un sistema, son una serie de instrucciones que un computador debe de seguir para completar un tarea asignada.

## ¿Para qué sirven los archivos binarios?
Son muy importantes para los computador y sistemas embedidos, dado que contiene todas las instrucciones para el hardware y se convierten en la base del software.

## Archivos SOF y archivo RBF

SOF (en inglés "SRAM Object File") contiene los datos necesarios para inicializar la FPGA con el hardware sintetizado. RBF es otra forma de representar la inicialización de la FPGA, con el propósito de hacerse desde una memoria flash. Este archivo se guardaen la tarjeta SD,y configurar la FPGA al reiniciarse.

# Generación de archivos binarios

## Generando el archivo SRAM Object (.sof)

1. [Abrir Quartus](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1-Quartus-Prime-Lite-19.1.0#open-quartus)

2. [Abrir un proyecto de Quartus](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1-Quartus-Prime-Lite-19.1.0#open-quartus-project)

3. Ir a _Processing_ > _Start Compilation_ para sintetizar el hardware de la FPGA.

![06_Start_Compilation](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/01_SRAM_Object_File/03_Start_Compilation.png)

4. Esperar que la sintetización termine (Este proceso puede durar varios minutos).

![04_Synthetization_Complete](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/01_SRAM_Object_File/04_Synthetization_Complete.png)

5. Revisar que el archivo SOF fue creado.

![05_SOF_File](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/01_SRAM_Object_File/05_SOF_File.png)

***

## Generación de raw binary file (.rbf)

1. [Abrir Quartus](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1-Quartus-Prime-Lite-19.1.0#open-quartus)

2. [Abrir un proyecto de Quartus](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1-Quartus-Prime-Lite-19.1.0#open-quartus-project) (The .sof file must be generated, if not, follow the steps in the previous section [Generating SRAM Object File (.sof)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2.4-Creaci%C3%B3n-de-archivo-binario-de-configuraci%C3%B3n-de-FPGA#generating-sram-object-file-sof)).

3. Ir a _File_ > _Convert Programming Files..._.

![03_Convert_Files](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/03_Convert_Files.png)

4. Una nueva ventana emergente saldará llamada _Convert Programming File_.

![04_Convert_Programming_File_window](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/04_Convert_Programming_File_window.png)

### En la ventana de _Convert Programming File_
5. Seleccionar _Raw Binary File (.rbf)_ en _Programming file type:_ de la sección _Output programming file_.

![05_Raw_Binary_File](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/05_Raw_Binary_File.png)

6. Seleccionar _Passive Parallel x16_ en _Mode:_.

![06_Mode](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/06_Mode.png)

7. Escoger un nombre para el archivo en _File name:_ (Se recomienda soc_system.rbf).

![07_File_Name](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/07_File_Name.png)

8. Seleccionar el item _SOF Data_ de la lista de archivos en la sección _Input files to convert_.

![08_SOF_Data](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/08_SOF_Data.png)

9. Luego presionar el botón _Add File..._.

![09_Add_File](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/09_Add_File.png)

### En la ventana de _Select Input File_
10. Escoger el archivo SOF que fue creado en la sintetización.

![10_SOF_File](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/10_SOF_File.png)

11. Presionar el botón _Open_.

![11_SOF_File_Open](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/11_SOF_File_Open.png)

### En la ventana _Convert Programming File_
12. Press the _Generate_ button in the _Convert Programming File_ window.

![12_Generate](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/12_Generate.png)

13. Presionar el botón _Close_ para terminar.

![13_Close](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/13_Close.png)

***

# Links de importancia
* [Compiling Hardware Design](https://rocketboards.org/foswiki/Documentation/GSRDCompileHardwareDesign)

Return to [3.2 Configuración de hardware y sintetización](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2-Configuración-de-hardware-y-sintetización)