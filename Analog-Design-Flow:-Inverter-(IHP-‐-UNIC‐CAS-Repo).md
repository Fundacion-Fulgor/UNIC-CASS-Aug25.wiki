# PDK Setting

Before performing any simulation, make sure you are working with the IHP-PDK: 

   ```bash
   set_pdk ihp-sg13g2
   ```

# XSchem

At the Environment Terminal, put the following line to open the XSchem Tool:


   ```bash
   xschem &
   ```
_If neglect "%", you can view the logs._

Once its opened, the _start_page.sch_ is presented. (You can neglect this step and go to the Inverter Section)

## Starting Page

<p align="center">
<img width="553" height="441" alt="image" src="https://github.com/user-attachments/assets/cbb7de13-a7f4-4d40-bd7d-bcfdcf690009" />
</p>

There are a lot of useful stuff. For example, Some environments cant load the modules so its a good practice to ensuring the models load. Just copy the _Spice Models_ for **ngspice** 

<p align="center">
<img width="188" height="318" alt="image" src="https://github.com/user-attachments/assets/520dd905-b7e8-463b-9035-9d6edd702952" />
</p>

Next, select the _IHP_testcases_ box and open it with the letter "e":

<p align="center">
<img width="909" height="412" alt="image" src="https://github.com/user-attachments/assets/972229a9-005d-4872-877a-9aee9a5c8043" />
</p>

For example, open the _Transient/tran_logic_not_ testbench:

<p align="center">
<img width="561" height="439" alt="image" src="https://github.com/user-attachments/assets/95cd75b6-1963-4ffd-91f1-39ad735b2249" />
</p>

To run the simulation you must:
1. Click on the netlist tab for the testbench's netlist creation.
2. Click on Simulate.
3. Click on the big arrow at the testbench to load the waves. 

## Inverter

First, we need to create an inverter symbol (without the testbench). So, once you have some exploring-experience, create a new schematic file with the "**+**" symbol or with _File-> Create New Window/Tab_ or with _Start new Xschem process_. Then, save the file in _home/designer_ or _home/designer/shared_.

<p align="center">
<img width="376" height="255" alt="image" src="https://github.com/user-attachments/assets/b2bb9504-4f94-4b12-9918-0f97027136b6" />
</p>

For device inserting, press _"Ctrl"+"i"_ to open the _Insert Symbol_ Tool. Go to "/.../ihpsg13g2/libs.tech/sg13g2_pr" library and select the desired devices. For the inverter we only need one nmos and one pmos. Using the low-voltage ones ("_/sg13_lv_nmos.sym_" and "_/sg13_lv_pmos_"): 

<p align="center">
<img width="363" height="204" alt="image" src="https://github.com/user-attachments/assets/a7a561a4-46c0-4d2c-9edd-940054f722ba" />
</p>

Then add the wires with "_w_" and the pins from the "_/../xschem_library/devices/iopin.sym_" to create an **Inverter**:

<p align="center">
<img width="626" height="730" alt="image" src="https://github.com/user-attachments/assets/83f40e91-c99f-49f2-8f45-0aaf5a42f30e" />
</p>