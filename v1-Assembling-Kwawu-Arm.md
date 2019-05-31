# Introduction

This chapter covers assembly of the majority of pieces of the original Kwawu arm not including any electronic/mechatronic components, this will mostly cover the assembly and stringing of the hand and its attachment to the arm component. This document assumes that you have all the components [ready and printed](v1-Printing). 

> All of the documentation here was copied from the "Printing and Assembly of Kwawu Arm 2.0 Socket Version" pdf which was written by Jacquin Buchanan, the original files can be found [here](http://ocltoolkit.h2020ibus.eu/product/kwawu-socket-design-external-affiliate-product).

# Preparation
## Parts and Tools
Make sure you have all of the mechanical parts listed [here](https://docs.google.com/spreadsheets/d/1J_KElpbI2e2fsmDbo6ZYc0AIcntSwFwn6EK6uJersbk/edit?usp=sharing) as well as the [required tools](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/wiki/v1-Parts-List#required-tools) (The hot glue gun and soldering iron are not needed for this portion of the assembly though having the multimeter handy is useful for troubleshooting).

## Preparing the Printed Parts 
Be prepared to sand, file and generally finish the parts. If you oriented the finger phalanx as suggested you will need to sand the curved back end of the parts. Added supports and spreading will mean the back is not round.

If the hand is printed small the holes for the strings can close from stringing during the printing process. Galvanized Picture hanging wire comes in many sizes at the local hardware store. It is generally stiff enough to force through the holes to open them up. In some cases you can force the wire through the opening then heat it with a solder iron and move it around to smooth the inside of the channels.

Clean the threads with a metal bolt or a Tap tool. The top of the palm has threads matching the setting in OpenSCAD. Try screwing the bolts in just the top of the palm. You may need to heat the bolt to help clean the plastic threads.
# Assembly
## Assembling the Hand
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-HandRender.jpg" width="500"> 

Arrange the finger pieces in order that they will fit on the hand. Each of the finger parts is different so you will want to be sure you have the right pieces in the correct order before you begin assembling the hand.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-FingerNumber.jpg" width="500"> 

> Note: The finger pieces have numbers embossed in them. These correspond to the finger numbers 1 to 5 starting with the thumb. The finger hinges only vary in length. So you can generally figure out which hinge is which by which hinge fits correctly in the finger slot. The hinge should fit snugly. Depending on your printer you may need to print the hinge slightly larger or slightly smaller to get a snug fit. This could be anywhere between 90%-115% scale, make sure you only scale along 2 axes to keep the length of the hinges the same if this is required. 

## Assembling The Forearm

If you are lucky enough to have a printer that is big enough to print the arm as 1 piece this section can be skipped. 

Use thick CA glue such as Superglue or two-part epoxy to adhere the two forearm pieces together. Use the toothpick to spread a small amount of glue along the connecting edges of the arm pieces. Two part epoxy sometimes works better than superglue, depending on the type of plastics.

For PLA you can create a slurry of PLA and chloroform to bond the 2 pieces together, if you use this method make sure to do it in a well ventilated area. 

## Thermoforming the Cuff
At this point before thermoforming you can trace and cut the foam to fit inside the cuff. Do NOT adhere the foam until after thermoforming. There is no form for the cuff. Just make sure when you form the cuff you use the end of the forearm to make sure the bolt holes line up.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-Cuff1.jpg" height="300"> 
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-Cuff2.jpg" height="300"> 

>NOTE: This document will not review how to thermoform, there are many videos online. Basically you heat the plastic until it is soft, form it, and wait of the plastic to cool in its new shape. Repeat until desired shape is created. PLA can be thermoformed using boiling water. PETG will require a heat gun to thermoform.

## Stringing The Hand
The hand is strung using the recommended Nylon Fishing which will be referred to as 'string' in the rest of this guide. 

>NOTE: The original Kwawu Arm was originally strung using a different method. There are 5 places on the inside of the palm with holes that allow the string to be tied off in the palm. *Ignore these holes* as they are not used.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-Stringing.jpg" height="500"> 

### Fingers
Red, Orange, Purple and Pink Strings.

1. Thread the string through a corresponding hole in the palm.
1. Thread it through the matching phalanx channel and hole.
1. Thread it through the finger end, back through the other phalanx channel and through the palm hole.
1. Tie off on the whippletree, you want the whippletree to be as close to the front of the palm interior as possible without it putting any pressure on the fingers. A few millimeters of clearance is ideal.
1. Repeat for the other 3 fingers

### Thumb
1. Thread the string through a corresponding hole in the palm.
1. Thread it through the matching phalanx channel and hole.
1. Thread it through the thumb end, back through the other phalanx channel and through the palm hole.
1. Tie the string off in a loop 
1. Get another length of string and tie it to the loop

Once you have finished tug on each of the strings to ensure that the pairs of fingers are balance, that the fingers can pull in fully and that there are no other issues.

## Attaching the Wrist Bolt and Brushing

Screw the wrist bolt into the forearm. Then put the 3D printed Wrist Compression Bushing over the
wrist bolt and screw the hand on. Make sure the flat side is towards the hand and the open side
towards the arm. The outer rim of the bushing will fit over the arm covering the gap. The Wrist
Compression Bushing allows the recipient to adjust the position of the hand by 1/4 turn in either
direction and still hold position. You can cut a washer out of the foam you are using for the lining rather then the TPU printed Bushing. The important thing is that the foam provides enough compression to hold the hand at various angles.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-ArmBolt.jpg" height="500"> 

You can now continue onto the [next chapter](v1-Assembling-Mechatronic-Components) for instructions on assembling the mechatronic components.









