# Introduction to the Kwawu Arm
The current hand we are working on is the [Kwawu (socket version)](http://ocltoolkit.h2020ibus.eu/product/kwawu-socket-design-external-affiliate-product) which we are modifying to contain 2-3 MG996R servos, 2-4 18650 batteries and some electronics. Below is a list of rough comparisons with the ArmPo and Unlimbited arm.

### Pros: 
* Offers and pinch AND power grip 
* More aesthetically pleasing 
* Does not use dental bands or elastics 
* Comes in solid, thermoformed and hand only (with standard ISO bolt fit) variations. 
* **Very** Good documentation on printing and assembly (with accurate assembly time estimation of ~40 hours)
* Source files are linked to and are easily accessible. 

### Cons:
* Requires printing of flexible filaments with a specific shore hardness
* Lifespan of flexible hinges not knows
* Socket Arm must be printed as 2 parts on current printers (Large 3D printer may solve this issue)
* The Full arm does contain more components

# OpenSCAD Modification to make Kwawu arm for easier preparation
There is a modified version of the *Kwawu_2.0_Prosthetic_Arm-_Socket_Version.scad* file located [here](https://drive.google.com/open?id=1x7jZoN6s8e0NWkgt_-Ps--LYUw0ht4aN). Download the Kwawu Assembly folder and open the scad file following the rendering documentation already supplied. The key difference is that many components of the arm have been group together and be arranged for 3D printing. An example is the 5 FingerEnds parts have now been grouped as a single 'part' in OpenSCAD maning that generating STL's is now much faster. If you want to print a normal Kwawu arm **Ignore the PowerBox 'part'**.

# OpenSCAD    