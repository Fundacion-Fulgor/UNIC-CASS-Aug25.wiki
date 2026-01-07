# PDK Setting

Before performing any simulation, make sure you are working with the IHP-PDK: 

   ```bash
   set_pdk ihp-sg13g2
   ```

# XSchem

1. Starting Page
2. Inverter Symbol
3. Inverter Testbench

At the Environment Terminal, put the following line to open the XSchem Tool:


   ```bash
   xschem &
   ```
_If neglect "%", you can view the logs._

Once its opened, the _start_page.sch_ is presented. (You can neglect this step and go to the Inverter Section)

## 1. Starting Page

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

## 2. Inverter Symbol

First, we need to create an inverter symbol (without the testbench). So, once you have some exploring-experience, create a new schematic file with the "**+**" symbol or with _File-> Create New Window/Tab_ or with _Start new Xschem process_. Then, save the file in _home/designer_ or _home/designer/shared_.

<p align="center">
<img width="376" height="255" alt="image" src="https://github.com/user-attachments/assets/b2bb9504-4f94-4b12-9918-0f97027136b6" />
</p>

For device inserting, press _"Ctrl"+"i"_ to open the _Insert Symbol_ Tool. Go to "/.../ihpsg13g2/libs.tech/sg13g2_pr" library and select the desired devices. For the **inverter** we only need one **nmos** and one **pmos**. Using the low-voltage ones ("_/sg13_lv_nmos.sym_" and "_/sg13_lv_pmos_"): 

<p align="center">
<img width="363" height="204" alt="image" src="https://github.com/user-attachments/assets/a7a561a4-46c0-4d2c-9edd-940054f722ba" />
</p>

Then add the **wires** with "_w_" and the **iopins** (input/output) from the "_/../xschem_library/devices/iopin.sym_" to create an **Inverter**:

<p align="center">
<img width="394" height="439" alt="image" src="https://github.com/user-attachments/assets/04b91006-ab8a-4f48-9f0c-9fd94d248d9c" />
</p>

Then we need an schematic symbol for the inverter: Go to Symbol Tab/ Make Symbol From Schematic. This creates an .sym with the same .sch name: "inverter.sym" and within the same folder. Then Open it with a new tab:

<p align="center">
<img width="527" height="171" alt="image" src="https://github.com/user-attachments/assets/11018af6-b993-486d-b767-1131deea6af5" />
</p>

Use "G" and "Alt+G" to play with the resolution. Modificate the symbol in the way you like:

<p align="center">
<img width="415" height="245" alt="image" src="https://github.com/user-attachments/assets/67478485-9431-4a7e-a537-4ab98d4b4d2d" />
</p>

Save it. We are ready for testbench creation.

***

For Layout-vs-Schematic Comparision and Verification (**LVS**), we must create an .spice to performing the comparision. First, go to the Options Tab and change the "Netlist format/ Symbol mode" to  "Spice netlist". Then, go to the Simulation Tab/ LVS and deselect the "_Use 'spiceprefix' attribute_" option and select the "_LVS netlist + Top level is a .subckt_". Then click on the Netlist Tab. This create an .spice file with the same .sch name: "_inverter.spice_" on the "home/designer/simulations" folder. You can modificate the .spice folder on Simulation Tab/ Set netlist dir. 

<p align="center">
<img width="338" height="287" alt="image" src="https://github.com/user-attachments/assets/50c0a2d1-6fbe-42a5-9b85-5ae5fefbe023" />
</p>

## 2. Inverter Testbench

Create a new schematic file with the name "tb_inverter.sch" and generate the testbench with the voltage sources (vsource.sym), the capacitive load (capa.sym) and all the nets (Tip: You can copy all the "tran_logic_not.sch" example, and pasting the "inverter.sym"). 

To simulate, make sure you have the original Simulation Options: without the "_LVS netlist + Top level is a .subckt_" option and with the "_Use 'spiceprefix' attribute_". 

The ngspice lines for timing and DC simulations are:

   ```bash
   
.param temp=27
.control
save all 
tran 50p 20n
meas tran tdelay TRIG v(in) VAl=0.9 FALl=1 TARG v(out) VAl=0.9 RISE=1
write tran_logic_not.raw
plot v(in) v(out)
reset
dc Vin 0 1.2 0.01
setplot dc1
plot v(in) v(out)
.endc
   ```
To make a pulse you need to set the source:

   ```bash
   value = "PULSE({vdd} 0 0.0 1p 1p {Tclk/4} {Tclk/2}) DC 0 AC 0)"
   ```
Where "vdd" may be "1.2 V" and "Tclk=100 n".

The model includes only the "mos_tt" corner!


To run the simulation you must:
1. Click on the netlist tab for the testbench's netlist creation.
2. Click on Simulate.


<p align="center">
<img width="1341" height="771" alt="image" src="https://github.com/user-attachments/assets/fca261f7-441a-4e48-889e-bad494751c3b" />
</p>

To time-ploting, you can use the monitor or add the plot line in the ngspice coding block to open another monitor window:

   ```bash
   plot v(in) v(out)
   ```

<p align="center">
<img width="518" height="263" alt="image" src="https://github.com/user-attachments/assets/71da4649-729f-42be-8fba-36119ca9caea" />
</p>

To perform an DC sweep you can reset the ngspice within the block and add:

   ```bash
   reset
dc Vin 0 1.2 0.01
setplot dc1
plot v(in) v(out)
   ```

This is the classical VTC plot!

<p align="center">
<img width="346" height="273" alt="image" src="https://github.com/user-attachments/assets/ee66e41e-9e77-4d0d-bb60-386e26b92fdc" />
</p>

Well done! The next step is **KLayout**!

# KLayout

First, we need to setting the environment for editing. Put the line in the terminal: 

   ```bash
   sudo chown -R designer /opt/pdks/ihp-sg13g2/
   ```
Next, open the Klayout Environment: 

   ```bash
    klayout -e &
   ```

Go to File/New Layout and set the _sg13g2 - IHP SiGe 130nm Techonology_. The top cell may be called "_inverter_" for this tutorial. Then press OK and save it as "inverter" in the same folder as the .sch one.




<p align="center">
<img width="405" height="313" alt="image" src="https://github.com/user-attachments/assets/3f2ad7dd-c3e7-4a46-8da9-a35cb2bfd46c" />
</p>

If you already had an .gds file, open it and go to File/Layout Properties to set the IHP-PDK.

Before adding instances, go to File/Setup and change de background to the desired theme:

<p align="center">
<img width="417" height="328" alt="image" src="https://github.com/user-attachments/assets/c5d1d9b4-dcc7-4930-a852-e32b8982742f" />
</p>

Then go to libraries/SG13_dev IHP [..] to add the nmos and pmos instances:

<p align="center">
<img width="227" height="266" alt="image" src="https://github.com/user-attachments/assets/d1b6b83a-ce3f-4dfd-8128-61ae38c3c7c8" />
</p>

Then set the "Levels" up to 2 and press the Techonology Button (T one) to sg13g2 to see all the IHP-PDK layers. Also in the Layers tab you can hide the empty layers to see the current ones.

<p align="center">
<img width="453" height="372" alt="image" src="https://github.com/user-attachments/assets/4cc6807e-cae0-4613-a340-dd9a1f439667" />
</p>

Now it's needed to change the width of the PMOS from 0.15u to 0.3u, as shown below. Please, don't change it in the geometry tab.

<p align="center">
<img width="453" height="372" alt="image" src="https://github.com/user-attachments/assets/5bb4d62d-6f45-497a-953f-06dcd39fe834" />
</p>

Now the change it's visible.

<p align="center">
<img width="453" height="372" alt="image" src="https://github.com/user-attachments/assets/7a04c7b8-50d8-4f88-8b9b-6c6e0fdf7a4a" />
</p>


Select both devices, and align them by using the Align tool located in Edit>Selection>Align.


<p align="center">
<img width="650" height="425" alt="image" src="https://github.com/user-attachments/assets/b0e78114-c803-4fff-9bf6-098aedc74e13" />
</p>


Now run the minimum DRC run check, in order to find the minimum distance of the devices.


<p align="center">
<img width="410" height="305" alt="image" src="https://github.com/user-attachments/assets/10680380-9650-4f18-bb60-15bff695fbe1" />
</p>

Through this method, we ensure to use the minimum device distance. 

<p align="center">
<img width="520" height="320" alt="image" src="https://github.com/user-attachments/assets/3faeb5b1-854a-498d-821f-f31d35b3edae" />
</p>


Once it's finished, the remainder errors should be related to the design dimentions, as density and area.

<p align="center">
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/0945d954-60fa-490c-aaf7-ae33cbfd91d7" />
</p>

Now create the Poly connection.

<p align="center">
<img width="750" height="410" alt="image" src="https://github.com/user-attachments/assets/3c0d2b51-2cfc-49b6-9f2c-29828eb6236e" />
</p>

For the remainder connections, just use the M1 metal.

<p align="center">
<img width="312" height="475" alt="image" src="https://github.com/user-attachments/assets/892ba56a-1c9c-4e18-acb9-addc84535dcb" />
</p>

Create the pins, follow the rule of Creating a box of MetalX.pin and place a text of the same layer over it.

<p align="center">
<img width="170" height="132" alt="image" src="https://github.com/user-attachments/assets/e84d2087-7d81-4eb7-a863-336e48cc2195" />
</p>

For the Poly pin, it's needed to make this shape.

<p align="center">
<img width="350" height="225" alt="image" src="https://github.com/user-attachments/assets/62077f29-5087-478a-a54c-eeaf154c5f59" />
</p>

This should be the result.

<p align="center">
<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/1aca3b25-d380-42eb-b720-e6dd1e08039a" />
</p>

The next step consists to build the bulk connection for the devices. For a PMOS a N plus contact is needed to move P carriers, and a P plus contact for the NMOS, in order to move N carriers. With that been said, we start creating two width 0.16um Active stripes, and extending the N-Well for the PMOS bulk.


<p align="center">
<img width="275" height="425" alt="image" src="https://github.com/user-attachments/assets/56bf02ea-f15f-41e6-b573-337808604cb5" />
</p>

Use DRC to check the enclosures. At this point, the challenge is to keep the design as compact as possible with the help of DRC.

<p align="center">
<img width="640" height="425" alt="image" src="https://github.com/user-attachments/assets/88b5cc25-bfc7-436f-af04-7750bacc30e5" />
</p>

Now we are ready to run LVS. Firstly, a reference netlist is needed for the comparison, this is already done in the simulation steps.

<p align="center">
<img width="500" height="275" alt="image" src="https://github.com/user-attachments/assets/8ab62cf1-075d-417f-9d00-d224e309b223" />
</p>

Once it's setup, click here and run.

<p align="center">
<img width="150" height="150" alt="image" src="https://github.com/user-attachments/assets/fa3b9639-b361-4847-82e2-64bb25e7b10e" />
</p>

If the design is correct, the tool will return match. Ultimately run DRC again then fix remainder errors.

<p align="center">
<img width="850" height="475" alt="image" src="https://github.com/user-attachments/assets/b66ecb16-18c1-49d4-8061-8f0610144f69" />
</p>

The next step is save the .gds and go to Magix to perform the parasitic extraction. 


# Magic

Run the `Magic` with the technology file from `IHP-SG13G2` in the same folder with `inverter.gds`

```sh
magic -rcfile ~/unic-cass/IHP-Open-PDK/ihp-sg13g2/libs.tech/magic/ihp-sg13g2.magicrc
```

In the Magic console, put the following line to perform the parasitic extraction: 

- Run the following commands in the `Magic` shell

```tcl
gds read inverter.gds
load inverter
cellname rename inverter inverter_h
flatten inverter
load inverter
select top cell
extract do local
extract all
ext2sim labels on
ext2sim
extresist tolerance 10
extresist
ext2spice lvs
ext2spice cthresh 0
ext2spice extresist on
ext2spice
```

