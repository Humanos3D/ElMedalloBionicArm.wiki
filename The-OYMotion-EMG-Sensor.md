## Introduction

The OYMotion sensor is a [moderately priced, off-the-shelf](https://www.dfrobot.com/product-1661.html) dry-electrode EMG sensor.  The dry electrodes, the price, and flexibility (e.g., it can be run from an arduino) make it a strong candidate sensor for our robotic arm.

## Physical description

The sensor consists of two electronics boards and interconnect cables.  The electrode board seems to be entirely passive and to consist of just the electrodes and wiring to a female PJ-342 (audio-style) 3-conductor connector.  The second board implements physical filtering and a differential amplifier.  It has three connections - ground, power (3.3V - 5.5V) and signal.  The signal is specified to operate between 0V and 3V, which corresponds to -1.5mV to +1.5mV on the input (i.e., 1000X gain).

## Getting started

The basic sensor operation is well documented [online](https://www.dfrobot.com/wiki/index.php/Analog_EMG_Sensor_by_OYMotion_SKU:SEN0240?gclid=EAIaIQobChMItLbJ9bqk4AIVA0SGCh1BJQYSEAAYASAAEgJBxfD_BwE), where working arduino code is also supplied.  This code has been committed to our repository [here](https://github.com/enable-medellin/robotic-arm/blob/master/emg/oymotion/arduino/OYMotion/OYMotion.ino).  Note that you'll need to install the included [EMGFilters library](https://github.com/enable-medellin/robotic-arm/tree/master/emg/oymotion/arduino/EMGFilters) in the Arduino IDE.  The physical setup I used is shown below.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/oy-emg-arduino.jpg" width="500">

The supplied arduino code includes a significant amount of filtering.  I.e., these data clean-up operations are performed in software rather than in hardware like in the [Protesis Avanzadas sensor](https://github.com/enable-medellin/robotic-arm/wiki/Protesis-Avanzadas-EMG-Sensor).

## Experience to Date

This sensor seems to generally work well, although at times I've noticed a growing oscillation appear on the signal.  When this happens, the signal becomes unusable.  It looks a little like the sort of noise you sometimes see when the sensor is in open air, so perhaps it's an issue with too-high skin resistance?  That said, this sensor worked well on Bryan, our first patient, when the Protesis Avanzadas sensor did not.  At this point we can't eliminate this sensor.
