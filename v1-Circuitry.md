# Introduction
This document will cover the preparation of all of the electronic components of the arm.
It will include a general schematic of the electronic components of the arm.
It will also include a detailed suggested layout for the main circuit board.

Basic electronics skills are assumed such as:
- Soldering
- Using a multi-meter
- Attaching heat-shrink to wires

# Overall Schematic
The complete electronic circuit for the robotic arm is seen below.
The components referred to may be seen [here](https://github.com/enable-medellin/robotic-arm/wiki/v1-Parts-List).
The 6V voltage converter is the [MP1584](https://didacticaselectronicas.com/index.php/fuentes-adaptadores/fuentes-variables/mini-fuente-voltaje-variable-alimentaci%C3%B3n-poder-suicheada-swicheada-regualdor-step-down-mp1584-detail).
The 5V voltage converter is the [7805](https://www.adafruit.com/product/2164).

Please note: The micro controller specified in the diagram is the Arduino Uno, but any Arduino-style micro controller may be used.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-CircuitDiagram.png">

The source for this circuit diagram can be found at [this file](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-CircuitDiagram.cddx) and may be edited on [this website](https://www.circuit-diagram.org/editor/) if needed.


# Recommended Circuit-board Layout
Current design can be found [here](https://drive.google.com/file/d/1jPrklBUdTEo0xP6IZcU2mfT_UK6Pt8eC/view?usp=sharing).

----- MOHITH TO MODIFY ------

## Instructions
1. Set MP1584 variable voltage converter to 6V
    1. Attach 7.4 V power source across "In+" and "In-" terminals
    1. Attach multi-meter probes across "Out+" and "Out-" terminals
    1. Turn the multimeter on to Voltage mode
    1. Use a screwdriver (if you don't have a screwdriver you can use a knife tip) to turn the screw on the voltage converter.
    1. Check the output voltage until it is at 6.0V. Repeat from previous step until this condition is satisfied.

------ MOHITH TO ADD -------

# Other Components
## Switches
## Battery
## EMG Custom Leads (optional)

# On replacing components
If you cannot source the arduino beetle or the voltage regulators you can use alternatives. The 6V voltage regulator should be able to withstand a 3A constant load. If you use another arduino the code should be able to be loaded identically. The arduino must have 2 analog read pins, 1 digital read pin and 2 pins capable of outputting PWM signals at a minimum. 

You may need to redesign you own circuit board. 