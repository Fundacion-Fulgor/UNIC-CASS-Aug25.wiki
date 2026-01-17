# How to simulate iocells and pads

First, clonate the following repository in your _/design_ folder: 

   ```bash
    git clone -b IO-xschem --recursive https://github.com/KrzysztofHerman/IHP-Open-PDK.git
   ``` 


Once it is cloned, to load the IOCELLS, open in the linux terminal the next folder:  
   ```bash
   /foss/designs/IHP-Open-PDK/ihp-sg13g2/libs.ref/sg13g2_io/xschem      xschem &
   ``` 

Then, Open the Xschem Tool and open the "Power_IO.sch" example in _\IHP-Open-PDK\ihp-sg13g2\libs.tech\xschem\sg13g2_io_tests_:

<p align="center">
<img width="684" height="398" alt="image" src="https://github.com/user-attachments/assets/6663c377-c904-4dd5-888c-f6d6efbd5eed" />
</p>

Then Run It! You can put your design inside the padring, in a custom way! 


<p align="center">
<img width="851" height="434" alt="image" src="https://github.com/user-attachments/assets/8b749c6f-e2e8-4667-98b2-f39fb8ecef47" />
</p>
 
All of the IOCELLS are in the following folder:  _\IHP-Open-PDK\ihp-sg13g2\libs.ref\sg13g2_io\xschem_


If you want to modelate the IOCELLS you can use the following templates: 


[Io testbenchs](https://github.com/leonardovazquez/UNIC-CASS/tree/main/io%20testbenchs)


For exmaple, to simulate the IOcells behavior (tb_sg13g2_io.sch): 


<p align="center">
<img width="1653" height="424" alt="image" src="https://github.com/user-attachments/assets/72bf0ad7-1031-4a7d-9aee-93f2b791e14a" />
</p>

***

You can also clonate the B. Murmann repo with a lot of examples:

   ```bash
    git clone -b IO-xschem --recursive https://github.com/bmurmann/EE628.git
   ``` 

There are a lot of examples like a full chip test, with the padring symbol and multi-projects testbench: 

<p align="center">
<img width="860" height="356.5" alt="image" src="https://github.com/user-attachments/assets/3ac5abb2-b0d4-4a53-9e94-8b0a7b7f13f4" />
</p>


<p align="center">
<img width="605.5" height="436.5" alt="image" src="https://github.com/user-attachments/assets/9adcbefc-d153-4c4c-a425-07507695bdfb" />
</p>
 

<p align="center">
<img width="492" height="442" alt="image" src="https://github.com/user-attachments/assets/bc1213f0-6d74-43af-8b02-e8546f66f151" />
</p>
 

