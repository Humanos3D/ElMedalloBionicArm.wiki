# Introduction

This documentation covers in mild detail how the CAD design for the arm works and why the Kwawu arm and OpenSCAD were specifically selected as the foundations for the CAD modifications. 

# Why the Kwawu Arm
The current prosthetic eNABLE Medellin is pursuing for mechatronic modification is the [Kwawu (socket version)](http://ocltoolkit.h2020ibus.eu/product/kwawu-socket-design-external-affiliate-product) which we are modifying to contain 2-3 MG996R servos, 2-4 18650 batteries and some electronics. Below is a list of rough comparisons with the ArmPo and Unlimbited arm to communicate some of the reasons we chose the Kwawu arm over pre-existing designs. 

### Pros: 
* Offers and pinch AND power grip 
* More aesthetically pleasing 
* Does not use dental bands or elastics 
* Comes in solid, thermoformed and hand only (with standard ISO bolt fit) variations. 
* **Very** good documentation on printing and assembly (with accurate assembly time estimation of ~40 hours)
* Source files are linked to and are easily accessible. 

### Cons:
* Requires printing of flexible filaments with a specific shore hardness
* Socket Arm must be printed as 2 parts on current printers (Large 3D printer may solve this issue)
* The full arm does contain more components

# Custom Created Parts (Not generated in OpenSCAD)

All parts not generated in OpenSCAD that are simply static geometry were made in programs such Fusion 360 or Inventor. STEP or source files have been provided. 
These files include:

-Servo Horns
-Lids 
-Lid Covers 
-Whippletrees
-EMG covers

# Why OpenSCAD

>OpenSCAD is software for creating solid 3D CAD models. It is free software and available for Linux/UNIX, Windows and Mac OS X. Unlike most free software for creating 3D models (such as Blender) it does not focus on the artistic aspects of 3D modelling but instead on the CAD aspects. Thus it might be the application you are looking for when you are planning to create 3D models of machine parts but pretty sure is not what you are looking for when you are more interested in creating computer-animated movies.

>OpenSCAD is not an interactive modeller. Instead it is something like a 3D-compiler that reads in a script file that describes the object and renders the 3D model from this script file. This gives you (the designer) full control over the modelling process and enables you to easily change any step in the modelling process or make designs that are defined by configurable parameters.

-[https://www.openscad.org/about.html](https://www.openscad.org/about.html)

In summary what OpenSCAD allows us to do is create designs that can be customised easily by people with no 3D modelling or coding experience. This is important in the eNABLE community to make the level of entry as low as possible.

### Pros:
- Allows for GUI parametric customisation
- Real time preview rendering or said customised part
- To customise designs no programming experience is needed 
- Open Source (free!)
- Allows for importing of STL's made in other CAD programs (like Solidworks or Fusion 360)
- Handles STL editing quite well
- Works on the thingiverse customiser (with the limitation that you cannot import STL's making this pro not applicable for us).

### Cons:
- Can be initially very confusing
- Text based editor means doing simple tasks like transforms must be done by trial and error
- No feedback to the code regarding the state of the model (i.e commands like "transform this piece to contact this wall" are impossible)
- Badly handles non manifold geometry 
- Sometimes generates non manifold geometry. Usually this is the fault of the user for not fudging the intersections of differences properly. However because there is no active feedback and limited console errors locating these faults can be very difficult when they happen.
- Speaking of surfaces: The program has inconsistent behaviour with taking the intersection and differences of perfectly aligned edges and surfaces, in some cases generating bad geometry. 
- Exporting lots of parts is not an automatic process so it can take time. 

It seems that the cons outweigh the pros but in our specific case we are not designing an arm once, we are designing many arms for many people. so while the initial writing of the code (and making the customisation work properly) takes more time initially it results in a customised arm that anyone can generate for their specific patient in less than an hour.
(Also the original Kwawu Arm was made in OpenSCAD so I really had no choice in the matter)

# Learning OpenSCAD
For self instruction on parametric design in OpenSCAD [this tutorial](https://www.thingiverse.com/thing:1201466) is very good and takes a day to complete (it also contains a link to a [series of videos](https://i.materialise.com/blog/en/openscad-tutorial) that are a great introduction to OpenSCAD). 

If you have a little programming experience (you've done a short course or are familiar with C languages) and some CAD experience too the linked tutorial should take you no more than a few hours.    

# OpenSCAD Modifications 
The OpenSCAD modifications from the original code are:
- Consolidating the hinges to 2 parts instead of 10 for faster generation. (this was attempted with the fingers too as they take a long time to individually generate but OpenSCAD refuses to correctly render more than one finger in a single part)
- Removing whipple trees, latch components and options for venting holes.
- Modifying the Arm1 (or complete arm if armpieces=1) component so with non scaling components to allow for fitting of servo motors and batteries. 
- Adding in a feature to extend the cuff piece to compensate for a large forearm to bicep ratio. 
- Adding a MotorMount Piece

Some of these parts will be covered with more detail after a technical overview of the code is completed. 

## Technical Overview of the Code
The Original Kwawu arm code and thus the El Medallo arm code works in the following way. Since it is easier to follow the workflow the code will be run through starting at the end.

- At the end of the file (~line 900) all the individual STL files that make the arm are imported. Here scaling, and minor mirrors and transformations that do not need to be modified are done. This especially prepares the files for further modification.
- Lines ~680-900 consist of code to generate bolt threads, I personally did not touch this code and have ignored it.
- Lines ~330-680 are modules (functions) that do any complex transforms and boolean operations on the objects. The part with the most complexity and most modifications done is the `arm1` piece
- Lines ~80-330 consist of the `print_part` module which manages part selection and final transforms to make the hands left/right and orients them for ideal printability. 
- Lines 1-80 take in user input and calculate variables to scale the parts in the rest of the code

Parts that are very simple and do not need boolean operations do not have a module and are simply generate within that `print_part` module 

## The Motor Box Part
The motor mount consists of the stl o_motorbox.stl which is **never** scaled intersected with the o_arm1interior.stl which **is scaled** with the rest of the arm based on user input. This creates a part that will *always* fit the 2 servo motors and will reliably fit inside the arm1 piece. 

## Arm1 Modifications
The modifications for the Arm1 part is more complex, it begins at ~line 490 with `module MakeArm(PieceNumber)`.

The best way to think of this code is as follows:
1. You want to add in space for 2 servo motors and 2 batteries
2. You create 2 'containers' which these batteries and servos will fit into (o_MotorAccess.stl and o_BatteryAccess.stl)
3. You remove the exterior walls of the arm that are encapsulated within these containers 
4. You remove the parts of the containers that are inside the arm

Unfortunately what happens in practice is that you cannot do these steps in order fragmenting the code. 
Pseudocode representing this process is as follows:
``` 
difference {
    Arm
    - MotorInterior
    - BatteryContainerInterior
    - ThreadsForBolt
    - HolesForElectronicsSeperator
}

+ difference {
    MotorBox 
    - Arm1Interior
}

+ difference {
    BatteryBox 
    - Arm1Interior
}
```

First it checks if you have the arm printing as 1 or 2 parts, then begins to subtract anything necessary, this includes spaces for the batteries, motors, wrist screws and electronics separator tab holes. 

## 'Test' part

This part exists to align the motor and battery components internally within the forearm piece. 
More Information coming in the near future. 


If you have any questions please email me at ovogelreed@gmail.com