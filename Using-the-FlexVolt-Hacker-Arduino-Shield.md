## Introduction

The [FlexVolt EMG System](https://www.flexvoltbiosensor.com) is a low-cost device that records and visualizes (via a Chrome plugin) sticker-based EMG signals. It is potentially very useful for baselining myoelectric signals, performing sensor proof of concept, etc. It also has the advantage that @bryn-davis knows the engineer/owner at FlexVolt.  We have had several of the [Arduino-based "hacker" boards](https://www.flexvoltbiosensor.com/hardware) donated - this model is well suited to our R&D needs, as you can get direct access to the signals and use them to control other hardware components using an Arduino board.


## Physical Hardware Setup

To get started you need the following hardware

1. A FlexVolt Hacker shield
1. A suitable Arduino board (Uno or Mega should work).
1. FlexVolt leads (note that they come in both three- and two-clip versions; you'll need at least one 3-clip).
1. Sticker electrodes

## Software Setup

There are two fairly straightforward steps to getting the FlexVolt Hacker setup.

1. Connect the Arduino board and install the FlexVolt driver using the Arduino IDE. The driver is kept [in our repository](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/emg/flex_volt/arduino/FlexVolt_Hacker_release_V1_3/FlexVolt_Hacker_release_V1_3.ino).
2. Install the [Chrome plugin](https://chrome.google.com/webstore/detail/flexvolt-viewer/oggkjipknfjppalhffdjjmbedlleamii) on your Chrome browser. You can read and manipulate the data on the Arduino, but this is a very convenient way of visualizing and recording signals (including the raw data).

## Taking Measurements

To take basic measurements follow these steps.

1. Attach the shield to the Arduino
1. Prepare your computer and the Arduino (see the **Software** section above)
1. Attach three sticker electrodes - two along the muscle you want to measure and one at a reference location (on top of a near-surface bone is a good candidate, although anywhere somewhat removed from the measurement seems to work OK).
1. Take a 3-clip lead and attach it to the desired channel input on the FlexVolt Hacker.  Then clip the white clip to the reference electrode, and the red and black to the other two (in either order is fine).
1. You can take up to four channels simultaneously.  If desired add additional sets of electrodes in suitable locations and connect to the FlexVolt Hacker.  Note that the reference signals are physically connected on the Arduino shield, so it's not necessary to add additional reference electrodes if you'd prefer not to.  Just add pairs of electrodes at the measurement location(s) and use 2-clip leads to connect.  
1. Use the Chrome app (see above) to view and record data.
1. If desired, use the `read_flexvolt` function in [this file](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/emg/flex_volt/python/flexvolt_tools.py) to pull data into Python for more detailed analysis.

## Use With Other Sensors

The FlexVolt electronics are primarily signal conditioning (differential amplification, etc.).  As a result we can try using it with other EMG sensors.  For example, the OYMotion 3-electrode board can be (at least qualitatively) read, with the FlexVolt used to replace the OYMotion amplifier board.  Very reasonable signals can be read by clipping a FlexVolt lead on to the OYMotion audio jack.  For example, try hooking up a standard 3 wet-electrode system to channel 1, and then using a two-lead clip to hook the OYMotion sensor into channel 2 (you'll only be using 2 of the 3 electrodes but that doesn't seem to matter much).  In the Chrome app you'll see highly correlated signals if the electrodes are close together.  Note however that the OYMotion sensor is sharing the reference electrode and so gives a cleaner signal than it might otherwise.


## Use as a Baseline Muscle Evaluation Tool

Gel-based sticker electrodes are a gold-standard for signal strength and quality, and so the FlexVolt potentially serves as a good system for experimentation and baselining. For example, we use it in our [patient evaluation](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/wiki/Patient-Sensor-Evaluation).