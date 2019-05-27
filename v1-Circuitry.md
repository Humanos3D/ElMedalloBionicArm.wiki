# Introduction
This document will cover the preparation of all of the electronic components of the arm.
It will include a general schematic of the electronic components of the arm as well as a detailed suggested layout for the main circuit board.

Basic electronics skills are assumed such as:
- Soldering
- Using a multimeter
- Attaching heat-shrink to wires

If you do not feel confident there are a lot of guides online for good soldering practises and basic hobbyist electronics. You can always practice by soldering header pins to a PCB and soldering wires together. 

# Overall Schematic
The complete electronic circuit for the robotic arm is seen below.
The components referred to may be seen [here](https://github.com/enable-medellin/robotic-arm/wiki/v1-Parts-List).
The 6V voltage converter is the [MP1584](https://didacticaselectronicas.com/index.php/fuentes-adaptadores/fuentes-variables/mini-fuente-voltaje-variable-alimentaci%C3%B3n-poder-suicheada-swicheada-regualdor-step-down-mp1584-detail).
The 5V voltage converter is the [7805](https://www.adafruit.com/product/2164).

Please note: The micro controller specified in the diagram is the Arduino Uno, but any Arduino-style micro controller may be used.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-CircuitDiagram.png">

The source for this circuit diagram can be found at [this file](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-CircuitDiagram.cddx) and may be edited on [this website](https://www.circuit-diagram.org/editor/) if needed.

> A Note on Estimated Battery Life
> - Battery energy capacity: 2 * 3000 mAh * 3.7 V = 80 kJ
> - Worst-case motor power usage: 2 * 6 V * 1.4 A (stall current, will be less than this) = 16.8 Watts
> - Voltage regulator efficiency ~90%.

> This equates to a 70 minute estimated motor run time under peak power usage (both motors constantly under stall current). It is expected that this will be sufficient for 12 hours of standard usage throughout the day, but further testing on this is needed.

# Breadboarding
We highly recommend testing the servos, EMG sensors and Arduino before you begin soldering them to a circuit board. You can load the code using [these instructions](v1-Loading-Code). 

### Preparing Components for Breadboarding
1. Set MP1584 variable voltage converter to 6V
    1. Attach 7.4 V power source across "In+" and "In-" terminals
    1. Attach multi-meter probes across "Out+" and "Out-" terminals
    1. Turn the multimeter on to Voltage mode
    1. Use a screwdriver (if you don't have a screwdriver you can use a knife tip) to turn the screw on the voltage converter.
    1. Check the output voltage until it is at 6.0V. Repeat from previous step until this condition is satisfied.
1. Solder the header pins to the Arduino Beetle
1. Preparing Battery
1. Priming JST connectors. 
1. Soldering Switches

------ MOHITH TO ADD -------

### Breadboard Layout
Place the header pins into the board and attach the servos and emg sensors. The lock switch can be simulated with loose breadboard leads. 
------ MOHITH TO ADD -------

# Recommended Circuit-board Layout
Current design can be found [here](https://drive.google.com/file/d/1jPrklBUdTEo0xP6IZcU2mfT_UK6Pt8eC/view?usp=sharing).

----- MOHITH TO MODIFY AND REMOVE OLD DESIGN FROM PUBLIC GOOGLE DRIVE ------
### Components to Prepare
1. Changing Connectors on Servos
1. Stripping the wires for the EMG

### Instructions
1. Solder in emg wires
1. Solder in servo JST connectors
1. Solder in battery assembly JST
1. Solder in jump wires
1. Solder in resistor
1. Solder in power management (5V and 6V line)
1. Solder in button
1. Solder in arduino
1. Adhere power chips with foam
1. Test and calibrate

### Tips
- Check for and clean connections and no short-circuits (by measuring resistance with the multi-meter) as you are soldering to make sure that connections are correct
  - This will make soldering take longer but likely save you time in the long-run is much easier to debug like this than waiting until you finish the soldering and not being able to identify where a short-circuit is.
