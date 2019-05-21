# Introduction
This document will cover the schematic of the electronic components of the arm.
It will include one possible layout for the main circuitboard in detail.
Basic soldering skills are assumed.

## Circuit Diagram
The complete electronic circuit for the robotic arm is seen below.

You can also open [this file](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-CircuitDiagram.cddx) on the website [here](https://www.circuit-diagram.org/editor/) to edit this circuit diagram if needed.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-CircuitDiagram.png">

## Stripboard Layout
Current design can be found [here](https://drive.google.com/file/d/1jPrklBUdTEo0xP6IZcU2mfT_UK6Pt8eC/view?usp=sharing).

To be improved. (and properly documented!)

# Other Components
## Switches
## Battery
## EMG Custom Leads (optional)

# On replacing components
If you cannot source the arduino beetle or the voltage regulators you can use alternatives. The 6V voltage regulator should be able to withstand a 5A constant load. If you use another arduino the code should be able to be loaded identically. The arduino must have 2 analog read pins, 1 digital read pin and 2 pins capable of outputting PWM signals at a minimum. 

You may need to redesign you own circuit board. 