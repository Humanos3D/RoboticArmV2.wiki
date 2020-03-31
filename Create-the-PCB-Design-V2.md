# **Background and introduction**

Something very particular in a PCB design is that you cannot change anything easily, if you have one mistake on it, there is no way you can fix it (at least not in a safe way). To make sure that everything goes perfectly in your PCB design you will have to consider too many variables, but the most important ones are the next three, so keep them in mind to get a nice PCB design:

1. How much current the circuit will need.
2. How much power every single device will waste.
3. How you will supply, connect and solder the circuit.

The other ones are also to be taken under consideration, but they are just to have something very organized and well done. We think that everyone has to be organized with their designs, and for that we suggest you to read the next [link](https://es.resources.altium.com/blog-de-dise%C3%B1o-de-pcb/top-5-de-recomendaciones-de-dise%C3%B1o-de-pcb-que-todo-dise%C3%B1ador-debe-conocer). The robotic arm luckly has a simple circuitry and it can be designed by everyone who is getting knowledge on PCB designs, here on this page we are going to show you and also explain you all the tips behind these three things with a great example which is the robotic arm "El Medallo".

This page is also meant to introduce everyone on how you can make, modify and order a PCB design. Besides, we show the one that we have designed for the robotic arm. To do this, we chose a reliable and open source software called EasyEDA mainly because it has multiple electronics devices and has a really good editor to make your personal footprints and designs. Also, we show you how you can order your PCB design to every single project you could have.

If you want to know the electronic considerations for the El Medallo´s PCB go to this [link](https://github.com/enable-medellin/robotic-arm/wiki/Technical-Requirements-For-A-PCB-Design), it will guide you to make your modifications in a good way. If you want only generate and order the PCB design stay in this particular page and follow the next protocol.

# **1. Download and install EasyEDA**

With this software, everything you do is saved on the EasyEDA´s cloud, so you will have to create an account inside here. To download the software you can go [here](https://easyeda.com/en), select your OS and it will download it easily. Open the EasyEDA.exec and select the designated location for the software. You can also just click on "Next", since it has by default your program files folder, you should see something similar as we show you below:

![Installing_EasyEDA](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture1.JPG)

# **2. Introduction to EasyEDA, modify shcematic and PCB**

Once you have installed EasyEDA, you can open it and create a new project. To do this just initialize EasyEDA with your account, go to Document-New-Project and then click on it as we show you below:

![Creating_Project](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture2.jpg)

EasyEDA is an easy-to-use software, the interface works by element selection and not by dragging. You can select elements on the left side, on EELib. Move the cursor to the canvas and then click, the element will place exactly in the same point you have choosen. There are multiple basics elements inside there, but if you need a specific one do not search on EELib, instead go to Libraries directly and put the name of what you need on the search bar. You can see the Libraries window right here:

![Looking_Footprint](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture3.JPG)

Play with it if you want to, you can also see this [tutorial](https://www.youtube.com/watch?v=30BYc0ikP6c&list=PLbKMtvtYbdPO8_eWuEP8J1NN99zdzzuAr). After you feel comfortable with the software, you can go to this [link](https://drive.google.com/drive/folders/1Kf4RJ1qZnDIHbA7CD_h-E-59HT2qz_Jt) and download the shcematic and PCB files for the second version.
> You can download the files for the first version also, but this page is meant to guide you with the second version.

Once you've downloaded the files you can open them by going to document-open-EasyEDA, then, you should have something like this:

![Schematic](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture4.JPG)

You can change anything you want, but once you finish your design you have go to "Convert" and click on "Convert to PCB".

![Convert_PCB](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture5.jpg) 

If the schematic has unfinished nets EasyEDA is going to warn you, but you can click on "No, Keep Going" and generate the PCB. Or you can directly open the PCB file same as you have done with the Schematic, for this go to docuemt-open-EasyEDA... and select the PCB file. After this, you should see something like this:

![PCB](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture7.JPG)

Once you have this you can go and click to "Generate Fabrication File":

![Gerber_Buttom](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture8.JPG)

Or go to [this link](https://drive.google.com/drive/folders/1XU9SLzBKXcdMcSccbpq1CJbTB5dvOs3X) and download the gerber files. The files are compressed in a zip file, we suggest you to leave it like this for the next stage when you are about to order the PCB. If you are going to generate the gerber files using EasyEDA, the software is going to warn you to do a design rule, but you can ignore it by clicking on "No, Generate Gerber" and it will show you the next figure:

![JLCPCB](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture9.JPG)

You can order the design directly to JLCPCB by clicking on "Order at JLCPCB", but we suggest only to generate the gerber files by clicking on "Generate Gerber". The software is going to download a zip file with all the gerber files and you can select which folder would you like to save it.

![Folder](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/PCB_Picture10.JPG)

by: MauricioZapata00
