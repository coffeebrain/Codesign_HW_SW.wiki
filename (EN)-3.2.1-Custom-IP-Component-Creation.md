Platform Designer comes with an IP catalog which is also able of generating new IP components through a tool named the _Component Editor_. If you don't know what an IP component is you can refer to [1.6 Componentes de  Propiedad Intelectual (IP en inglés)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-1.6-Componentes-de-Propiedad-Intelectual-(IP-en-inglés)).

## How to add a new Verilog IP component

1. [Open Quartus](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-2.1-Quartus-Prime-Lite-19.1.0#open-quartus)

2. [Open Quartus Project](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-2.1-Quartus-Prime-Lite-19.1.0#open-quartus-project)

3. Open Platform Designer from _Tools_ > _Platform Designer_.

![03_Open_Platform_Designer](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/03_Open_Platform_Designer.png)

4. When the file chooser windows prompt open your project's .qsys file.

![04_Open_qsys_file](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/04_Open_qsys_file.png)

5. On the _IP Catalog_ tab click on the _New..._ button.

![05_New_IP](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/05_New_IP.png)

6. In the new window fill the _Name:_, _Display name:_ and any other field you consider for your component's creation.

![Component Editor](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/06%20-%20Component%20Editor.png)

7. Click _Finish..._ to save your design.

![New component](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/07%20-%20New%20component.png)

8. Then in the new _Save Changes_ windows click on _Yes, Save_. A new tcl file should be created with the components name that you've chosen.

![Save changes](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/08%20-%20Save%20changes.png)

9. Search for the new IP component in the Project or Library Section at the _IP Catalog_ tab. If you filled the _Group_ field when creating a section with this name must have the newly created component.
> IMG
10. Chose your IP component and click on _Edit..._.
> IMG

From this step on there are several ways of configuring your IP components:
  * Manual Creation of signals
  * Using a template
  * With a Verilog, VHDL or System Verilog existing file

<!--- # Manual Creation of signals
11. In the new opened window go to the _Signals & Interfaces_ tab.
> IMG
12. In the container below _Name_ click on <<add interface>> and select _Clock Input_.
> IMG
13. Name your clock interface as you desire (clock is a good choice).
> IMG
14. Then click on <<add signal>> below the _Clock Input_ interface.
> IMG
15. Name your clock signal as you desire (clk is a good choice).
> IMG
16. Now click on <<add interface>> and select _Reset Input_.
> IMG
17. Name your reset interface as you desire (reset is a good choice).
> IMG
18. Then click on <<add signal>> below the _Reset Input_ interface.
> IMG
17. Name your reset signal as you desire (reset is a good choice).
> IMG
18. Now click on <<add interface>> and select _Reset Input_.
> IMG
19. Name your reset interface as you desire (reset is a good choice).
> IMG
20. Then click on <<add signal>> below the _Reset Input_ interface.
> IMG
21. Name your reset signal as you desire (reset is a good choice).
> IMG
--->

# Using a template
11. From the _Templates_ menu choose _Add Typical AXI4 Slave_.

![Typical AXI4 Slave template](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2011%20-%20Typical%20AXI4%20Slave%20template.png)

12. Go to the _Signals & Interfaces_ tab.

![Signals and Interfaces](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2012%20-%20Signals%20and%20Interfaces.png)

13. See the newly created interfaces and signals, add more if you need.

![Address size](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2013%20-%20Address%20size.png)

14. You can create a Conduit if you need to expose an input or output to the FPGA portion.

![Conduit](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2014%20-%20Conduit.png)

15. A new interface is added.

![New Conduit](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2015%20-%20New%20Conduit.png)

16. Change the name of the new interface as desired.

![Change conduit name](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2016%20-%20Change%20conduit%20name.png)

17. Associated a reset signal to the interface.

![Conduit reset signal](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2017%20-%20Conduit%20reset%20signal.png)

18. Create a new conduit signal.

![Conduit new signal](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2018%20-%20Conduit%20new%20signal.png)

19. Change the name of the new conduit signal as desired.

![Change signal name](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2019%20-%20Change%20signal%20name.png)

20. Change the signal width as desired.

![Signal width](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2020%20-%20Signal%20width.png)

21. The signals must be now ready (add others if you need it).

![Signals ready](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2021%20-%20Signals%20ready.png)

22. Create synthesis file from the signals and interfaces in the _File_ window.

![Create synthesis file](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2022%20-%20Create%20synthesis%20file.png)

23. A new emergent window appear to create the HDL template.

![Create HDL](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2023%20-%20Create%20HDL.png)

24. Choose your destination path.

![Change HDL path](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2024%20-%20Change%20HDL%20path.png)

25. You can open the file explorer to choose your file desination.

![Open window](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2025%20-%20Open%20window.png)

26. Save you HDL file.

![New path](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2026%20-%20New%20path.png)

27. Finish the IP component design by clicking on _Finish..._.

![Finish](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2027%20-%20Finish.png)

28. Save the changes by clicking on _Yes, Save_ option.

![Save changes](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2028%20-%20Save%20changes.png)

29. A new window showing the saving process appears.

![Saving](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2029%20-%20Saving.png)

30. After returning to Platform Designer main window click on _Add..._ from the _IP Catalog_ tab.

![Add](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2030%20-%20Add.png)

31. A new window for adding component appears (configure if parameters where added to IP design).

![Add window](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2031%20-%20Add%20window.png)

32. A new disconnect component appears in the _System Contents_ tab.

![New IP added](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2032%20-%20New%20IP%20added.png)

33. Make the desired conections.

![Interconnect](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2033%20-%20Interconnect.png)

34. Export your _Conduit_ signals by double clicking in the _Export_ column from the _Conduit_ row.

![Exporting](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2034%20-%20Exporting.png)

35. The _Conduit_ is succesfully exported.

![Exported](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2035%20-%20Exported.png)


36. If two components share the same address an error will appear. If no you can jum to step 39.

![Base memory error](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2036%20-%20Base%20memory%20error.png)

37. Assign new address manually, or automatically by going to _System_ > _Assign Base Addresses_.

![New base address](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2037%20-%20New%20base%20address.png)

38. Save the system.

![Save](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2038%20-%20Save.png)

39. Then click on _Generate HDL..._ button.

![Generate HDL](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2039%20-%20Generate%20HDL.png)

40. Click on _Generate HDL..._.

![Generation](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2040%20-%20Generation.png)

41. A progress bar with messages will appear while generating.

![Generating](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2041%20-%20Generating.png)

36. When the generation ends a message similar to the following will appear.

![Generation completed](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2035%20-%20Generation%20completed.png)


<!---
# With a Verilog, VHDL or System Verilog existing file
This method requires you to have a Verilog, VHDL or System Verilog file that mets the IP component signals standard.
11. Go to the _Files_ tab.
> IMG
12. Choose the _Add File..._ button
> IMG
--->

***

# Relevant Links
* [Making Qsys Component](https://people.ece.cornell.edu/land/courses/ece5760/DE1_SOC/Making_Qsys_Components_15_0.pdf)

Return to [3.2 Hardware Configuration and Synthetization](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-3.2-Hardware-Configuration-and-Synthetization)