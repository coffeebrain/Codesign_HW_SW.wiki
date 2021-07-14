Para que el sistema funcione con la FPGA a través del HPS deben existir una gran cantidad de configuraciones. Afortunadamente, la mayoría de estas configuraciones ya están hechas en el proyecto de referencia **GHRD**, el cual provee de una conexión básica entre la FPGA y el HPS. Este sistema viene listo para que nuevos componentes IP puedan ser incluidos y creados. Se puede refiere a [1.6 Componentes de  Propiedad Intelectual (IP en inglés)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-1.6-Componentes-de-Propiedad-Intelectual-(IP-en-inglés))
para mayor información. Si ya creó un componente IP personalizado (encontrado en [3.2.1 Creación de componentes IP personalizados](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2.1-Creación-de-componentes-IP-personalizados)) puede agregarlo y conectarlo al sistema. Esta sección explica como se hace este proceso.

## Conceptos clave usados en esta sección

* [2.1.1 Platform Designer (anteriormente Qsys)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1.1-Platform-Designer-(anteriormente-Qsys))

***

# Componentes básico de GHRD Platform Designer

* hps_0
* hps_only_master
* fpga_only_master
* sysid_qsys
* clk_0
* onchip_memory2_0
* intr_capturer_0
* jtag_uart

***

# Agregando nuevos componentes IP a Platform Designer

1. [Abrir Quartus](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1-Quartus-Prime-Lite-19.1.0#open-quartus)

2. [Abrir proyecto de Quartus](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1-Quartus-Prime-Lite-19.1.0#open-quartus-project)

3. [Abrir Platform Designer](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1-Quartus-Prime-Lite-19.1.0#open-quartus-project)

4. Al regresar a la ventana principal de _Platform Designer_ haga click en _Add..._ de la pestaña _IP Catalog_.

![Add](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2030%20-%20Add.png)

5. Una nueva ventana para agregar el componente aparece (configure los parámetros si hay en el diseño IP).

![Add window](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2031%20-%20Add%20window.png)

6. Un nuevo componente aparece desconectado en la pestaña de _System Contents_.

![New IP added](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2032%20-%20New%20IP%20added.png)

7. Haga las conexiones mostradas en la siguiente imagen para su nuevo componente.

![Interconnect](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2033%20-%20Interconnect.png)

8. Exporte sus señales _Conduit_ haciendo doble click en la columna _Export_ de la fila _Conduit_. Si tiene más de una, exporte todas.

![Exporting](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2034%20-%20Exporting.png)

9. El _Conduit_ queda exportado a la FPGA.

![Exported](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2035%20-%20Exported.png)

10. Si dos componentes comparten la misma dirección aparecerá un error. Sino, puede saltar el paso 39.

![Base memory error](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2036%20-%20Base%20memory%20error.png)

11. Asigne la nueva direeción manualmente, o automaticamente al ir a la opción _System_ > _Assign Base Addresses_.

![New base address](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2037%20-%20New%20base%20address.png)

12. Guarde el sistema.

![Save](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2038%20-%20Save.png)

13. Haga click en _Generate HDL..._.

![Generate HDL](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2039%20-%20Generate%20HDL.png)

14. Haga click en _Generate_ en la nueva ventana.

![Generation](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2040%20-%20Generation.png)

15. Una barra de progreso con mensajes aparecerá durante la generación.

![Generating](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2041%20-%20Generating.png)

16. Cuando la generación termine un mensaje similar al siguiente aparecerá.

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

# Links de importancia
* [Making Qsys Component](https://people.ece.cornell.edu/land/courses/ece5760/DE1_SOC/Making_Qsys_Components_15_0.pdf)

Retornar a [3.2 Configuración de hardware y sintetización](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2-Configuración-de-hardware-y-sintetización)


In Platform Designer main window:
1. In the IP Catalog tab search the desired IP Component and selected it.
2. Click in the "Add..." button.

A new emergent window appear with the **Block Diagram** and **Parameters**:
3. Choose the desired parameters (if the are parameters to be selected).
4. Click on "Finish".

***

# Connecting Platform Designer IP Component



Return to [3.2 Configuración de hardware y sintetización](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2-Configuración-de-hardware-y-sintetización)