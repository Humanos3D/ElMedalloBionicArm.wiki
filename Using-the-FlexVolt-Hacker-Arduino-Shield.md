## Introduction

The [FlexVolt EMG System](https://www.flexvoltbiosensor.com) is a low-cost device that records and visualizes (via a Chrome plugin) sticker-based EMG signals. It is potentially very useful for baselining myoelectric signals, performing sensor proof of concept, etc. It also has the advantage that @bryn-davis knows the engineer/owner at FlexVolt.  We have had several of the [Arduino-based "hacker" boards](https://www.flexvoltbiosensor.com/hardware) donated - this model is well suited to our R&D needs, as you can get direct access to the signals and use them to control other hardware components using an Arduino board.


## Physical Hardware Setup

To get started you need the following hardware

1. A FlexVolt Hacker shield
1. A suitable Arduino board (Uno or Mega should work).
1. FlexVolt leads (note that they come in both three- and two-clip versions; you'll need at least one 3-clip).
1. Sticker electrodes

To take basic measurements follow these steps.

1. Attach the shield to the Arduino
1. Prepare your computer and the Arduino (see the **Software** section below)
1. Attach three sticker electrodes - two along the muscle you want to measure and one at a reference location (on top of a near-surface bone is a good candidate, although anywhere somewhat removed from the measurement seems to work OK).
1. Take a 3-clip lead and attach it to the desired channel input on the FlexVolt Hacker.  Then clip the white clip to the reference electrode, and the red and black to the other two (in either order is fine).
1. Use the Chrome app (see below) to view and record data.
1. If desired, use the `read_flexvolt` function in [this file](https://github.com/enable-medellin/robotic-arm/blob/master/emg/flex_volt/python/flexvolt_tools.py) to pull data into Python for more detailed analysis.

## Software

Point to Arduino code in the repository.  Chrome plugin.  Recording data.

## Taking Measurements

Color coding for the leads.  Reference electrode.  Shared reference between channels.

## Use With Other Sensors

Provides convenient amplifier and software.  Not necessarily representative - use as qualitative only.

## Use as a Baseline Muscle Evaluation Tool

Why this is a good choice (sticker electrodes are a gold standard).  Refer to TBD protocol.