# Binary files

## What are binary files?
A binary file is a sequence of 0s and 1s (binary digits) that are saved into memory associated by a computer resource called a file. These aren't intended to be understand by a person, but rather by the hardware in a system, they mean a series of instructions that a computer must follow to complete a task.

## For what are the binary files used?
These are very important for computers and embedded systems, since they contain all the instructions for the hardware and are the base for the software.

## SOF file and RBF file

SOF stand for SRAM Object File and it contains the necessary data to initialize the FPGA with the hardware that was synthetized. RBF is another way of representing the FPGA initilization intended to be used from a flash memory for FPGA initialization. This file will lie on the SD card, and will configure the FPGA every time on boot.

# Binary files generation

## Generating SRAM Object File (.sof)

1. [Open Quartus](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1-Quartus-Prime-Lite-19.1.0#open-quartus)

2. [Open Quartus Project](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1-Quartus-Prime-Lite-19.1.0#open-quartus-project)

3. Go to _Processing_ > _Start Compilation_ to synthetize the FPGA hardware.

![06_Start_Compilation](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/01_SRAM_Object_File/03_Start_Compilation.png)

4. Wait till the synthetization ends (This process may take several minutes).

![04_Synthetization_Complete](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/01_SRAM_Object_File/04_Synthetization_Complete.png)

5. Check that the SOF file was created.

![05_SOF_File](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/01_SRAM_Object_File/05_SOF_File.png)

***

## Generation of raw binary file (.rbf)

1. [Open Quartus](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1-Quartus-Prime-Lite-19.1.0#open-quartus)

2. [Open Quartus Project](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1-Quartus-Prime-Lite-19.1.0#open-quartus-project) (The .sof file must be generated, if not, follow the steps in the previous section [Generating SRAM Object File (.sof)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2.4-Creaci%C3%B3n-de-archivo-binario-de-configuraci%C3%B3n-de-FPGA#generating-sram-object-file-sof)).

3. Go to _File_ > _Convert Programming Files..._.

![03_Convert_Files](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/03_Convert_Files.png)

4. A new emergent window named _Convert Programming File_ is opened.

![04_Convert_Programming_File_window](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/04_Convert_Programming_File_window.png)

### In the _Convert Programming File_ window
5. Select _Raw Binary File (.rbf)_ in _Programming file type:_ from the _Output programming file_ section.

![05_Raw_Binary_File](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/05_Raw_Binary_File.png)

6. Select _Passive Parallel x16_ in _Mode:_.

![06_Mode](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/06_Mode.png)

7. Choose a name for the file in _File name:_ (soc_system.rbf is recommended).

![07_File_Name](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/07_File_Name.png)

8. Select _SOF Data_ item from the files list in the _Input files to convert_ section.

![08_SOF_Data](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/08_SOF_Data.png)

9. Then press the _Add File..._ button.

![09_Add_File](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/09_Add_File.png)

### In the _Select Input File_ window
10. Choose the SOF file that was created in the synthetization.

![10_SOF_File](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/10_SOF_File.png)

11. Press _Open_ button.

![11_SOF_File_Open](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/11_SOF_File_Open.png)

### In the _Convert Programming File_ window
12. Press the _Generate_ button in the _Convert Programming File_ window.

![12_Generate](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/12_Generate.png)

13. Press the _Close_ button to end.

![13_Close](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/02_Raw_Binary_File/13_Close.png)

***

# Relevant Links
* [Compiling Hardware Design](https://rocketboards.org/foswiki/Documentation/GSRDCompileHardwareDesign)

Return to [3.2 Hardware Configuration and Synthetization](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-3.2-Hardware-Configuration-and-Synthetization)