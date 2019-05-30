# Introduction

<img src="https://github.com/enable-medellin/general/blob/master/wiki_images/electronics%20outside%20forearm.JPG" width=700 align="middle">


This document will cover the preparation of all of the electronic components of the arm.
It will include a general schematic of the electronic components of the arm as well as a detailed suggested layout for the main circuit board.

Basic electronics skills are assumed such as:
- Soldering/Desoldering components
- Connection testing using a multimeter
- Incorporating insulation solutions such as heat shrink, glues and foam

If you do not feel confident there are a lot of guides online for good soldering practices and basic hobbyist electronics. You can always practice by soldering (and desoldering) header pins to a PCB and soldering wires together. 

# Overall Schematic
The complete electronic circuit for the robotic arm is seen below.
The components referred to may be seen [here](https://github.com/enable-medellin/robotic-arm/wiki/v1-Parts-List).
The 6V voltage converter is the [MP1584](https://didacticaselectronicas.com/index.php/fuentes-adaptadores/fuentes-variables/mini-fuente-voltaje-variable-alimentaci%C3%B3n-poder-suicheada-swicheada-regualdor-step-down-mp1584-detail).
The 5V voltage converter is the [7805](https://www.adafruit.com/product/2164).

Please note: The micro controller specified in the diagram is the Arduino Uno, but any Arduino-style micro controller may be used.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-CircuitDiagram.png" align="middle">

The source for this circuit diagram can be found at [this file](https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-CircuitDiagram.cddx) and may be edited on [this website](https://www.circuit-diagram.org/editor/) if needed.

# Breadboarding
We highly recommend testing the servos, EMG sensors and Arduino before you begin soldering them to a circuit board. You can load the code using [these instructions](v1-Loading-Code). 

### Preparing Components for Breadboarding
1. Set MP1584 variable voltage converter to 6V
    1. Attach the power source (2x18650 Batteries) across "In+" and "In-" terminals
    1. Attach multi-meter probes across "Out+" and "Out-" terminals
    1. Turn the multimeter on to Voltage mode
    1. Use a screwdriver (if you don't have a screwdriver you can use a knife tip) to turn the screw on the voltage converter.
    1. Check the output voltage until it is at 6.0V. Repeat from previous step until this condition is satisfied.
1. Solder the header pins to the Arduino Beetle
1. Preparing Battery
1. Priming JST connectors
1. Soldering Switches



### Breadboard Layout
Place the header pins into the board and attach the servos and emg sensors. The lock switch can be simulated with loose breadboard leads. 

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-Circuitry-Breadboard.png" align="middle">

# Recommended Circuit-board Layout
This layout is based on the components and PCB available to us at the time. Your goal during circuit fabrication should be to have overall dimensions of 40mm by 40mm by 12mm (thickness). Based on your specific parts availability the optimal layout may differ.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-Circuitry-PCB.png" width=800 align="middle">

The layout above is an accurate representation of how each component is positioned and wired in the circuit. However, we were able to replicate this design with a smaller PCB by place components under the arduino and voltage regulators. This allowed us to comply with the size requirements to smoothly position in the device's forearm.

<img src="https://github.com/enable-medellin/general/blob/master/wiki_images/circuit%20finalized.jpg" height=500 align="middle">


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
1. Solder in arduino - must be the last component soldered to the PCB in order to reduce heat flow through integrated circuit
1. Adhere power chips with foam
1. Test and calibrate

### Circuit Fabrication Tips
- Visually inspect each soldered joint for compliance with schematic, size, appearance, shorts, and residual damage to components/PCB; cooled solder joints will appear dull and globular, indicating questionable continuity across the connection; long applications of heat to the PCB, integrated circuits, and other components can lead to circuit failure/shorting and potential fire hazard
- Use a multi-meter to test connections (by measuring the resistance across contacts) after creating each new soldering joint; this will slow down your fabrication process, but likely save future worry during test/debugging; identified discontinuities can be addressed immediately rather having to reverse engineer in the case of future malfunction
