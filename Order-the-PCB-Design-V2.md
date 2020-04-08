
# **Introduction**

Here is the electronic part list that make up the main circuitry and the procedure to order the PCB design of the Robotic Arm V2, if you want to learn about the creation process of the PCB, the software that was implemented and where to download it, or if you want to change the design you can go [here](https://github.com/enable-medellin/RoboticArmV2/wiki/Create-the-PCB-Design-V2) 
# **1. Order The PCB**

To order the PCB go to the next [page](https://www.pcbway.com/orderonline.aspx?x=100&y=100&num=10&Layersquote=2&Thicknessquote=1.6), create an account and put the next PCB specifications:

Specification|Description|
| :-----------: | :-----------: |
|Board type|Single Pieces|
|Different Design in Panel|(Leave it by default-No select)|
|Size (single)|40 mmX44 mm or 1.57 inchX1.73 inch (Those are the dimensions that El Medallo´s PCB has by default, put your dimensions if you have other ones)|
|Quantity (single)|10-Or the number of cards you would like to order|
|Layers|2 Layers(Leave it by default)|
|Material|FR-4(Leave it by default)|
|FR4-TG|TG 130-140(Leave it by default)|
|Thickness|1.6mm(Leave it by default)|
|Min Track/Spacing|8/8mil=0.2032mm|
|Min Hole Size|0.3mm(Leave it by default)|
|Solder Mask|Green(Select whatever you like)|
|Silkscreen|White(Remember not to use strong color for your designs)|
|Gold fingers|No(Leave it by default)|
|Surface Finish|HASL with Lead(Leave it by default)|
|Via Process|Tending vias (Leave it by default)|
|Finished Copper|5 oz Cu(1oz of Cu=1.37mil=0.0347mm)|
|Extra pcb product number|Unchecked(Leave it by default)|

The specifications should look as we show you below:

![Order_1](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture11.JPG)

![Order_2](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture12.JPG)

PCBWay is going to calculate the amount of money you will have to pay to order the PCB, according to your design specifications and shipping. Besides, it shows you the building time and the time for shipping.
Continuing with your order, you will have to upload the zip gerber file you have downloaded before and they are going to inspect your design to make sure everything is ok and is according to the previous specifications you have ordered. This inspections won't last more than 2 or 3 hours (or they can also send you an e-mail) and they will respond if something has to be changed or if everything is ok. For our PCB Design, everything is ok and there shouldn´t be a problem with this.
> If you feel kind of lost on this step, go to this [Tutorial](https://www.youtube.com/watch?v=DMLStEh2eiY).
***
After that, you can make the payment for the design and wait until it arrives to the address you have entered. Remember to keep all the bills and information they have given you, just in case something goes wrong with the shipping.

# **2. Order And Solder The Devices**

Once you have the PCB card, it should be similar as we show you below:

![Phisical_PCB](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture13.JPG)

In this card we use the next devices (Remember to get a package with plenty of each one):

|Device|Buy Link|
| :-----------: | :-----------: |
|![1K](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture1.JPG)|[1K Resistor 0805 (1/4W)](https://www.didacticaselectronicas.com/index.php/componentes-pasivos/resistencias/montaje-superficial-smd/0805-1/resistencia-1k-0805-smd-superficial-1-4w-0805-detail)|
|![3.3K](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture1.JPG)|[3.3K Resistor 1206 (1/4W)](https://www.didacticaselectronicas.com/index.php/componentes-pasivos/resistencias/montaje-superficial-smd/1206-1/resistencias-1206-3-3k-ohm-smd-14w-resistencia-superficial-1206-detail)|
|![5.1K](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture1.JPG)|[5.1K Resistor 1206 (1/4W)](https://www.didacticaselectronicas.com/index.php/componentes-pasivos/resistencias/montaje-superficial-smd/1206-1/resistencias-1206-smd-5-1k-1-4w-superficial-1206-detail)|
|![Capacitor](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture2.JPG)|[0.1uF Ceramic Capacitor-50V](https://www.didacticaselectronicas.com/index.php/componentes-pasivos/capacitores/ceramicos/capacitor-ceramico-01uf-50v-encapsulado-0805-condensadores-smd-superficial-detail)|
|![2A_Fuse](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture3.JPG)|[2A Fuse 0451-125V](https://www.didacticaselectronicas.com/index.php/componentes-pasivos/fusibles/superficiales-smd/fusible-r%C3%A1pido-smd-0451-2a-micro-fusible-r%C3%A1pido-fusible-montaje-superficial-fusible-smd-451-2a-detail)|
|![Arduino_Nano](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture4.JPG)|[Arduino Nano](https://www.bigtronica.com/poblado/sistemas-arduino/tarjetas-arduino/9-arduino-nano.html?search_query=arduino+nano&results=10)|
|![Voltage_Regulator](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture5.JPG)|[MP1584EN Voltage Regulator](https://www.bigtronica.com/poblado/fuentes-de-alimentacion/192-fuente-dc-dc-regulador-3a-mp1584en.html?search_query=MP1584&results=1)|
|![Headers](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture6.JPG)|[Male Header 2.54mm 1x40](https://www.bigtronica.com/poblado/componentes-mecanicos/borneras-conectores/1669-header-macho-254mm-x-40-pines.html?search_query=Header+angulo&results=1) and [Male Header 2.54mm 2x40](https://www.didacticaselectronicas.com/index.php/suiches-y-conectores/headers/header-macho-2x40p-en-l-2-54mm-regleta-conector-header-macho-en-l-en-angulo-header-macho-2x40l-2x40p-2x40-pines-con-089-detail)|
|![JST_Connectors](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/SMD_Picture7.JPG)|[JST Connectors](https://www.didacticaselectronicas.com/index.php/cables/con-conector/jst/kit-conectores-jst-2p-blanco-cable,-conector,-jst,-a%C3%A9reo,-dos-lineas,-2p-detail)|

After getting all the devices you can continue with soldering the circuit, to do this please follow the next step by step:
1. Solder the 3.3K and 5.1K resistors in the bottom layer.
2. Solder the Fuse and the capacitors. The 1K resistor and 2x1 Angle male header into the lock switch's footprint in the top layer.
3. Configure the MP1584EN's output to 5V. Then, you can solder this regulator in the top layer.
4. Solder the Arduino Nado in the top layer, we suggest to do this only to the pins you need and do it slowly (Take you time). To every single pin you solder, let it cool down by blowing the pin and also the arduino. This is meant to not damage the arduino and meltdown the ATMEGA.
5. Solder the 2x6 Angle male header to the servos and EMG footprints and the JST connector to batteries footprint.

Once you finish you should have something similar as we show you here:

![Finished_Circuit](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture14.JPG)

So now you have finished!. We hope this page has helped you.

By: MauricioZapata00