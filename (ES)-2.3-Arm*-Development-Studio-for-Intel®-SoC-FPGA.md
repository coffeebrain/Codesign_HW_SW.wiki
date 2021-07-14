1. Go to [Arm* Development Studio for Intel® SoC FPGA](https://fpgasoftware.intel.com/armds/2020.0/?platform=linux&download_manager=direct).
2. Choose "2020.1" in "Select release".
3. Choose your operating system (in this case "Linux") in "Operating System".
4. Download "Arm* DS for Intel® SoC FPGA" (1.5 GB).

## Installation

1. Go to downloaded setup path.
```bash
cd <your-setup-path>
```

2. Untar the downloaded file.

```bash
tar xf DS000-BN-00001-r20p1-00rel1.tgz
```

3. Enter the new created directory.

```bash
cd DS000-BN-00001-r20p1-00rel1.tgz
```

4. Run the bash file with root privileges.

```bash
sudo ./armds-2020.1.sh
```

![01 - Setup](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/2_Software_Tools/2.3%20ARM%20DS/01%20-%20Setup.png)

5. Accept the license agreement by typing _yes_.

6. Run requirement checks by typing _yes_.

7. Select installation path (default is recommended, in this case press _Return_ key).

![02 - Agreemnt](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/2_Software_Tools/2.3%20ARM%20DS/02%20-%20Agreemnt.png)

8. Create the new installation directory if it doesn't exit by typing _yes_.

![03 - Path](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/2_Software_Tools/2.3%20ARM%20DS/03%20-%20Path.png)

9. Run postinstall scripts by typing _yes_.

![04 - Post install](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/2_Software_Tools/2.3%20ARM%20DS/04%20-%20Post%20install.png)

## Running
1. Start an Embedded Command Shell.

```bash
~/intelFPGA/19.1/embedded/embedded_command_shell.sh
```

2. Start an Arm DS Shell

```bash
/opt/arm/developmentstudio-2020.1/bin/suite_exec -t "Arm Compiler 5" bash
```

3. Run the command

```bash
armds_ide
```

## Licensing
[DS-5 Community Edition](https://developer.arm.com/tools-and-software/embedded/legacy-tools/ds-5-development-studio/editions/customized-editions/intel-soc-fpga/community-edition)