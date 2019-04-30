# Introduction to the Kwawu Arm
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
* Lifespan of flexible hinges not knows
* Socket Arm must be printed as 2 parts on current printers (Large 3D printer may solve this issue)
* The full arm does contain more components

# OpenSCAD modification for easier Kwawu Arm preparation
Download the [Kwawu Assembly folder](https://drive.google.com/open?id=1x7jZoN6s8e0NWkgt_-Ps--LYUw0ht4aN) and open the scad (*Kwawu_2.0_Prosthetic_Arm-_Machatronic Version.scad*) file following the rendering documentation already supplied. The key difference is that many components of the arm have been group together and be arranged for 3D printing. An example is that the hinges have now been grouped as a single 'part' in OpenSCAD maning that generating STL's is now much faster. If you want to print a normal Kwawu arm generate all other pieces in the regular scad file also contained in the Kwawu Assembly Folder. 

# OpenSCAD Modification for Motor Mount
There are **ongoing** modifications being made to the Kwawu socket arm scad files to allow for a motorised version. This modification currently has space for 2 MG996R servo motors and fits into the 'Arm1' part of the Kwawu arm. More functionality will be added in the future.

Currently the arm only works with an arm length of 220 and forearm width of 265. To assemble simply place put the servos sideways into the printed 'PowerBox' part. Screw the motors in and simply slide the part into the printed forearm socket.

## Technical details
To make this modification the internal geometry of the 'Arm1' part was generated using openscad. The scad files used to generate this geometry is located in the [Kwawu_Assembly](https://drive.google.com/open?id=1lI8LIE_Njh6E-HL_Zd7xGf6ZPXWppW60) and titled *Kwawu_2.0_PowerBox.scad*. This scad file serves as a good example of how OpenSCAD works. For further self instruction in OpenSCAD [this tutorial](https://www.thingiverse.com/thing:1201466) is very good and takes a day to complete. This interior of the forearm can then be taken as the intersection with another solid to conform it to the inside surface of the Kwawu. 



If you have any questions please email me at ovogelreed@gmail.com