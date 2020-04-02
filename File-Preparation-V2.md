# Introduction

This document will walk you through the process of using OpenSCAD to size and make printable STL files for the Robotic Arm V2. You should already have the required patient measurements from the [Patient Information](https://github.com/enable-medellin/el-medallo-bionic-arm/wiki/v1-Patient-Information)

# Downloading and Installing OpenSCAD
To download and install OpenSCAD you need the latest development snapshot to be able to use the customizer feature. Unlike the old stable version which has a yellow program icon, the development snapshot has a blue icon. You can find it here: [http://www.openscad.org/downloads.html#snapshots](http://www.openscad.org/downloads.html#snapshots), if you want to learn how to use the software for the first time you can check the [file preparation](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/wiki/v1-File-Preparation) for the previous version, there is a detailed explanation on how to change parameters and sizing all the elements.

# CAD Files
All the files for the El Medallo 2 (at least the CAD portion) can be found [here](https://drive.google.com/open?id=1aJMjnBAVQVhkLMHuHbcVKKd_ftCwgcwu).

# The OpenSCAD files
## Modifications to the Kwawu Arm
The El Medallo v2 is a modification of the [Kwawu Arm 2.0 (socket verison)](https://www.thingiverse.com/thing:2841281) and all changes will be discussed with relative to this rather than the first El Medallo. 

### Added OpenSCAD components are: 
- Arm2 Interior: this is used to help create a form fitting sleeve (a low tech socket) that fits inside the arm. Instructions for this can be found [here](https://github.com/enable-medellin/el-medallo-bionic-arm/wiki/v1-Form-Fitting-Insert) otherwise it is not covered in these documents. 
- MotorBox: this is the main added component and hold the motor and a PCB, it slides in the _Arm_ component

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-PartMotorBox.JPG" height=150 align="middle">

- PCB Clips: 4 of these are used and attached to the _MotorBox_ component and hold the PCB in place

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-PartPCBClips.JPG" height=150 align="middle">

- MotorAccess: This is a lid that attaches to the _Arm1_ component and covers the spool access hole

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-PartMotorAccess.JPG" height=150 align="middle">

### Modified OpenSCAD components are
- Arm1: this has been modified to have access holes to insert the spool as well as to provide extra space for the internal components if they do not neatly fit inside the arm. This happens automatically as the device is scaled

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-PartArm1.JPG" height=200 align="middle">

- Cuff: the cuff now has a mount for the battery box.
<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-PartCuff.JPG" height=150 align="middle">

### Other added components
- Battery Box: This holds the batteries and is clipped to the _Cuff_
- Battery Lid: This lid affixes to the _BatteryBox_ and covers the batteries
- Spool: This attaches to the internal servo motor and pulls on the hand tendon.

### A note about OrientMotorBox()

The position of the stl files in space within the original Kwawu arm construction is very important. When parts are imported and combined with other components the position matters greatly. OrientMotorBox is a transformation and rotate that moves the MotorBox to align with the o_arm1.stl component. It takes into account parametric customisation of the placement of the internal components of the parts. 

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-OrientMotorBox1.JPG" width=300 align="middle">

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-OrientMotorBox2.JPG" width=300 align="middle">

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-OrientMotorBox3.JPG" width=300 align="middle">

This is also used whenever a part needs to be placed relative to the motor box then applied to the arm part such as access holes, screw holes or cuts to make sure components can still fit. If you need to make a modification to the arm where its position relative to the motor or PCB is essential then you can place it relative to the MotorBox part then apply the OrientMotorBox() translation. 

## A guide to using the the customiser

Along with the customisation options already provided by the Kwawu Arm 2.0 there are extra tabs for placing the PCB and to move the newly added internal components.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-OpenScadMenus.JPG" width=150 align="middle">

The only added feature in the arm sizing menu is an option to make the cuff attachment clips higher. This allows you to properly thermoform the cuff in cases where patients have much larger forearm residues than their bicep. 

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-CuffHeighten1.JPG" width=300 align="middle">

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-CuffHeighten2.JPG" width=300 align="middle">

### PCB Options
In this menu you can decide to add a PCB, this will modify the internal motor mount and the arm1 component to allow space and an attachment method for the PCB. The PCB options available to you are: 

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-PCBMenu.JPG" width=300 align="middle">

- PCB Width: Enter the width (shorter side) of your PCB from edge to edge. This will modify the CAD files to allow for the correct mounting and space internally for your PCB. 
- PCB Length: Enter the length of your PCB from edge to edge. This will modify the CAD files to allow for the correct mounting and space internally for your PCB. 
- PCB Height: This determines the height of the pegs that clip to the PCB. If your PCB is on a flat surface measure the distance between the surface and the top of the board. 
-PCB Clearance: This controls the extra space above the PCB for it to fit into the forearm. Measure the distance from the top of the board to the highest component on the board. 

You can play around with these settings observing the 'testfordevelopment' part (and you can select "shownonprintedinternals"=yes to see the space allocated for the PCB in cyan) to see how the arm1 and motorbox geometry is modified.  

### Placement of Internals
These settings allow you to move the internal components of the prosthetic to allow a better fit.  

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-v2-InternalsMenu.JPG" width=300 align="middle">

- InternalMotorPosX/Y/Z: These move around the placement of the motor and circuit board within the arm
- ShowNonPrintedInternals: This displays cad models for the motor, spools and shows the PCB in cyan. This way you can see how the internal components fit and if there are any collisions.
- PCBX/Y Modifier: It does the same function as InternalMotorPosX/Y/Z but with the PCB.

# Using the 'Placement of Internals' menu effectively

Your goal is to move the slider bars around trying to optimise for the following:
- Least amount of overflow into the arm1 part creating ugly boxes on the exterior of the arm
- Have sufficient space for the spool to fit on the motor. You can 'ShowNonPrintedInternals' and it will be obvious if the spool is colliding with the arm as it will be cut
- Have the spool be relatively central so the tendon is not manipulated unnecessarily 

by: Oliver Vogel-Reed