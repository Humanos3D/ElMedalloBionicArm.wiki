# Introduction

This chapter covers assembly of the majority of pieces of the Kwawu arm not including any electronic/mechatronic components, this will mostly cover the assembly and stringing of the hand and its attachment to the arm component. This document assumes that you have all the components [ready and printed](v1-Printing). 

> The majority of the documentation here was copied from the "Printing and Assembly of Kwawu Arm 2.0 Socket Version" pdf which was written by Jacquin Buchanan, the original files can be found [here](http://ocltoolkit.h2020ibus.eu/product/kwawu-socket-design-external-affiliate-product).

# Preparation
## Non-Printed Parts
- 80-100 lbs Strength braided Fishing Line. Dyneema is the name of material used in recommended fishing line. For a 100% size hand you will need about 10 feet.
- 3/8” Thick Self-Adhesive Firm Foam. This lines the inside of the Forearm and the Cuff. Medical grade foam is better. Inexpensive foam can grow mold, and deteriorate over extended use. I often use neoprene as a washable durable compromise.
- 8 x Velcro straps, 8” to 12” long, 1” wide, non-elastic (often sold as cable straps). You may prefer 2” wide straps of the same type.
- Metal or Nylon bolts. I recommend you use metal or store bought nylon bolts instead of the 3D printed ones. For the Elbow I recommend a Metal bolt. To hold the palm together I recommend store bought Nylon bolts (they are lighter than metal and durable). You may choose to use the printed ones for esthetic reasons in the palm and elbow. All the bolt threads are generated as standard ISO metric sizes.
- 10mm small threaded screws
- ThreadLocker Blue Gel. Recommended to put on the bolt threads so they do not work loose. You can use glue if you do not have this.

## Tools for Assembly
### Required Tools
We tried to keep the required tools list as short as possible.
- Sandpaper for cleaning up parts after printing
- Thick CA glue such as Super glue for assembling the forearm and sealing the knots in the fishing line. Two part epoxy can be used to assemble arm pieces.
- Phillips head screwdriver to fit the tensioner bolts.
- Hexagonal Allen wrench or Robertson square head drive. Depends if you use metal purchased bolts or the 3d printed bolts.
- Sharp knife or scissors to cut the fishing line.
- Pot of hot water for thermoforming.
### Recommended tools
- Small flat file , Small round file , Medium half round file; to clean printed parts.
- Toothpick or similar disposable fine tip to help spread the glue.
- Utility knife or razor to help clean parts. A sharp razor is helpful to clean “stringing” off the flexible parts.
- A pair of needle nose pliers can come in handy.
- A heat gun is very useful for thermoforming. And some leather gloves to handle the hot plastic. (This replaces the required boiling water)
- Plasti Dip - clear. I paint this on the fingertips and the entire palm grip area. It is durable when used with the primer.
- A thread Tap tool is handy. You can always heat a metal bolt and use it to clean the threads in the plastic. But a tapping tool is made to do this. You likely will only need a few sizes.

## Preparing the Printed Parts 
Be prepared to sand, file and generally finish the parts. If you oriented the finger phalanx as suggested you will need to sand the curved back end of the parts. Added supports and spreading will mean the back is not round.

If the hand is printed small the holes for the strings can close from stringing during the printing process. Galvanized Picture hanging wire comes in many sizes at the local hardware store. It is generally stiff enough to force through the holes to open them up. In some cases you can force the wire through the opening then heat it with a solder iron and move it around to smooth the inside of the channels.

Clean the threads with a metal bolt or a Tap tool. The top of the palm has threads matching the setting in OpenSCAD. Try screwing the bolts in just the top of the palm. You may need to heat the bolt to help clean the plastic threads.
# Assembly
## Assembling the Hand
<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-HandRender.jpg" width="500"> 

Arrange the finger pieces in order that they will fit on the hand. Each of the finger parts is different so you will want to be sure you have the right pieces in the correct order before you begin assembling the hand.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-FingerNumber.jpg" width="500"> 

> Note: The finger pieces have numbers embossed in them. These correspond to the finger numbers 1 to 5 starting with the thumb. The finger hinges only vary in length. So you can generally figure out which hinge is which by which hinge fits correctly in the finger slot. The hinge should fit snugly. Depending on your printer you may need to print the hinge slightly larger or slightly smaller to get a snug fit. This could be anywhere between 90%-115% scale, make sure you only scale along 2 axes to keep the length of the hinges the same if this is required. 

## Assembling The Forearm

If you are lucky enough to have a printer that is big enough to print the arm as 1 piece this section can be skipped. 

Use thick CA glue such as Superglue or two-part epoxy to adhere the two forearm pieces together. Use the toothpick to spread a small amount of glue along the connecting edges of the arm pieces. Two part epoxy sometimes works better than superglue, depending on the type of plastics.

For PLA you can create a slurry of PLA and chloroform to bond the 2 pieces together, if you use this method make sure to do it in a well ventilated area. 

## Thermoforming the Cuff
At this point before thermoforming you can trace and cut the foam to fit inside the cuff. Do NOT adhere the foam until after thermoforming. There is no form for the cuff. Just make sure when you form the cuff you use the end of the forearm to make sure the bolt holes line up.

>NOTE: This document will not review how to thermoform, there are many videos online. Basically you heat the plastic until it is soft, form it, and wait of the plastic to cool in its new shape. Repeat until desired shape is created. PLA can be thermoformed using boiling water. PETG will require a heat gun to thermoform.

## Stringing The Hand
The hand is strung using the recommended Nylon Fishing which will be referred to as 'string' in the rest of this guide. 

>NOTE: The unpowered version of the Kwawu Arm that this arm is modelled from was originally strung using a different method. There are 5 places on the inside of the palm with holes that allow the string to be tied off in the palm. *Ignore these holes* as they are not used.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-Stringing.jpg" height="500"> 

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

## Mounting the Motors

First screw the servo motors into the 'Motor Box' component. Once they are mounted rotate the servos as far as they will go to their neutral position as shown below, in operation the servos will move in opposite directions to close the fingers. Then insert the mounted servos into the forearm.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-Motor1.jpg" width="300"> 

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-Motor2.jpg" width="300"> 

## Attaching the Hand

Screw the wrist bolt into the forearm. Then put the 3D printed Wrist Compression Bushing over the
wrist bolt and screw the hand on. Make sure the flat side is towards the hand and the open side
towards the arm. The outer rim of the bushing will fit over the arm covering the gap. The Wrist
Compression Bushing allows the recipient to adjust the position of the hand by 1/4 turn in either
direction and still hold position. You can cut a washer out of the foam you are using for the lining rather then the TPU printed Bushing. The important thing is that the foam provides enough compression to hold the hand at various angles.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-Motor3.jpg" width="600"> 

## Tie the Tendons into the Motors

Thread the string through the wrist bolt and tie them onto the printed servo horns as shown in the image below. You want to leave about 5-10cm of slack between where you tie the knots and where the servo horns will mount to the motors to facilitate easy knot tying but without excess string. 

Tie the thumb string on last as it needs some slack relative to the fingers on the same horn. This is because the thumb needs a relatively small amount of string to be pulled for it to fully close compared to the fingers. I would advise rotating the servo in your hand to assess the amount of extra slack the thumb needs in order for the thumb and fingers to fully close simultaneously. 

Once you have tied all the strings to the horns (1.) rotate them to tighten the string and (2.) press them onto the servos. The strings should be slightly tight without pulling in any of the fingers and all strings should run between the 2 servos as the horns will be rotating in opposite directions to close the fingers.  Screw the horns into the servos using the bolts supplied with the servo. 

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-Motor5.jpg" height="300"> 

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-Motor6.jpg" height="300"> 

>The recommended way to tie the knots is show below. This is a simple knot that is easy to tie that will hold very well. The only downside is that the knot is difficult to take apart and it is often easier to cut the knot off and tie it again assuming you have enough excess string. 

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-AssemblingKwawuArm-Motor4.jpg" width="400" align="middle"> 

## Insert the Switches and Battery Case

## Assemble the EMG Units

## Attach and Insert the Circuit Board

## Insert the Socket

## Finishing the Hand

### Attach the Palm Top
Run the string from the whippletree in the hand down the center of the Wrist Bolt. Use the Palm bolts to screw the top and bottom together. Take care to make sure the knuckle hinges have seated properly on both sides of the palm. I recommend store bought Nylon bolts to hold the palm together. They are durable and lighter than metal.

### Put on the Lids

### Attach the Cuff

### Putting in the TPU Liner

### Fingertips and Palm Grip
Follow the instructions for the Plasti Dip and Plasti Dip Primer to paint on the fingertips and the entire palm grip area. It is durable when used with the primer. I tend to follow the instructions to use a brush and paint the Plasti-dip on two layers.

Lee Tippi gel fingertips can be stretched over each finger and thumb tip to provide a soft and tacky surface for an improved grip. Lee Tippi gel finger tips provide a very good grips though tend to wear out in a few months.











