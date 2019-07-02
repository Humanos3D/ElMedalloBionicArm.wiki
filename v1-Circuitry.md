# Introduction

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/electronics%20outside%20forearm.JPG" width=700 align="middle">


This document will cover the preparation of all of the electronic components of the arm.
It will include a general schematic of the electronic components of the arm as well as a detailed suggested layout for the main circuit board.

Basic electronics skills are assumed such as:
- Soldering/Desoldering components
- Connection testing using a multimeter
- Incorporating insulation solutions such as heat shrink, glues and foam

If you do not feel confident there are a lot of guides online for good soldering practices and basic hobbyist electronics. You can always practice by soldering (and desoldering) header pins to a PCB and soldering wires together. 

# Overall Schematic
The complete electronic circuit for the robotic arm is seen below.
The components referred to may be seen [here](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/wiki/v1-Parts-List).
The 6V voltage converter is the [MP1584](https://didacticaselectronicas.com/index.php/fuentes-adaptadores/fuentes-variables/mini-fuente-voltaje-variable-alimentaci%C3%B3n-poder-suicheada-swicheada-regualdor-step-down-mp1584-detail).
The 5V voltage converter is the [7805](https://www.adafruit.com/product/2164).

Please note: The micro controller specified in the diagram is the Arduino Uno, but any Arduino-style micro controller may be used.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-CircuitDiagram.png" align="middle">

The source for this circuit diagram can be found at [this file](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-CircuitDiagram.cddx) and may be edited on [this website](https://www.circuit-diagram.org/editor/) if needed.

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

    Get a row of header pins (like the ones below) and push out every second pin. You want to end up with remaining pins in a row. Then solder 2 sets of header pins onto the holes on the arduino indicated below.

    <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Circuitry-HeaderPins.jpg" align="middle" height=200>
    <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Circuitry-BeetlePins.jpg" align="middle" height=200>
1. Battery unit

    The battery module consists of: 
    1. a male JST connector (to lead to the board) 
    1. a 10A fuse and a container to mount it in (a micro size fuse is preferable for size)
    
    Solder these pieces together as shown below. 

    <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Circuitry-BatteryUnit.png" align="middle" height=300>

### Breadboard Layout
Place the header pins into the board and attach the servos and emg sensors. The switches can be simulated with breadboard leads. You can also connect the battery to the breadboard by sticking breadboard leads into the terminals of the male JST or, you can get a female JST connector and 'tin' (cover the ends with solder) the wires and use that to attach the battery to the breadboard. 

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Circuitry-Breadboard.png" align="middle">

# Circuit Board

### Recommended Layout
This layout is based on the components and PCB available to us at the time. Your goal during circuit fabrication should be to have overall dimensions of 40mm by 40mm by 12mm (thickness). Based on your specific parts availability the optimal layout may differ. The recommended layout we used is shown below as well as our final prototype board. 

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Circuitry-PCB.png" width=800 align="middle">

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/circuit%20finalized.jpg" height=500 align="middle">

### Components to Prepare
1. Changing Connectors on Servos
    1. Cut the wires on the Servos so they are only ~6cm long and expose the ends, either with the wire stripper (if you have one) or the wire cutters
    1. Tin the ends of the wire with solder
    1. Solder the wires to the board end of a 3 pin JST connecter

    <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Circuitry-CustomServo.jpg" height=300 align="middle">
1. Stripping the wires for the EMG

    We will be attaching the '3 pin female header - 3 pin male JST' leads that come with the EMG sensor directly to our custom board. 
    1. Cut the leads leaving ~8cm of lead between the cut and the male JST connector. Expose the ends
    1. Tin the ends with solder to prepare them for board mounting. 
1. Soldering Switches

    Prepare both switches by soldering a female JST connector to the 2 terminals of the switch 

    <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Circuitry-Switch.jpg" align="middle" height=300>

### Recommended Circuit-board Layout
This layout is based on the components and PCB available to us at the time. Your goal during circuit fabrication should be to have overall dimensions of 40mm by 40mm by 12mm (thickness). Based on your specific parts availability the optimal layout may differ. The recommended layout we used is shown below as well as our final prototype board. 

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Circuitry-PCB.png" width=800 align="middle">

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/circuit%20finalized.jpg" height=500 align="middle">

### Instructions
For each of these components, make sure that they are pre tinned with solder (except the arduino beetle) and then attach them to the board as shown in the graphic above. Below is our recommended order for soldering, this helps to prevent excessively heating any of sensitive electronics like the 6V regulator and Arduino. 
1. Solder in emg wires
1. Solder in servo JST connectors
1. Solder in the JST connectors for the battery and power switch
1. Solder the battery and power switch JST free ends to each other
1. Solder in jumper wires (the various leads connecting points of the board together)
1. Solder in resistor
1. Solder in power management chips (5V and 6V line)
1. Solder in button
1. Solder in arduino. This should be the last component soldered to the PCB in order to reduce heat flow through integrated circuit
1. Adhere power chips with foam
1. Test and calibrate

### Circuit Fabrication Tips
- Visually inspect each soldered joint for compliance with schematic, size, appearance, shorts, and residual damage to components/PCB; cooled solder joints will appear dull and globular, indicating questionable continuity across the connection; long applications of heat to the PCB, integrated circuits, and other components can lead to circuit failure/shorting and potential fire hazard
- Use a multi-meter to test connections (by measuring the resistance across contacts) after creating each new soldering joint; this will slow down your fabrication process, but likely save future worry during test/debugging; identified discontinuities can be addressed immediately rather having to reverse engineer in the case of future malfunction
