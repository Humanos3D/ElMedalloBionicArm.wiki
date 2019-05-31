## Introduction

Jorge from Protesis Avanzadas has loaned us a few of their EMG sensors to try out.  Depending on performance and cost (Jorge suggests a single sensor may cost COP 150,000 - 200,000), these may be a viable sensor to include in our robotic arm.  In contrast to the OYMotion sensor, the differential amplifier is implemented in a board colocated with the dry electrodes.  This potentially has advantages for signal quality.  The electronic gain can also be physically adjusted via a screw.

## Physical Description and Pins

The sensors and electronics are housed in a nice little printed case, as shown below.

**Protesis Avanzadas Sensor - Front (Left) and Back (Right)**

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/pa-emg-front.jpg" width="300">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/pa-emg-back.jpg" width="300">

The front side of the sensor includes three dry electrodes, while the back has a screw to adjust the gain of the differential amplifier, and three LEDs to give an easy visualization of the signal.

The three pins are for power (+5V on center pin, GND on pin furthest from the gain adjustment screw) and signal (pin closest to the adjustment screw).

We have also looked inside the sensor and confirmed what you'd expect.  I.e., the pin furthest from the adjustment screw is connected to what appears to be a ground plane, the center pin connects to many components (consistent with powering them), and the pin closest to the screw connects to two components (generally consistent with an amplifier output).

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/pa-emg-open1.jpg" width="300">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/pa-emg-open2.jpg" width="300">

Note that the IC chip names have been removed (I presume to stop us reverse engineering the electronics).


## Basic Functionality

I have powered the sensor using the 5V output from an Arduino board.  The LEDs do seem to illuminate with signal, as expected, provided that the gain is adjusted OK.  Jorge says the output voltage is in the 0-4.2V range.

An Arduino can be used to easily power and read the device (see below and [this sketch](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/emg/protesis_avanzada/arduino/ReadAnalogVoltage/ReadAnalogVoltage.ino)).

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images//pa-emg-arduino.jpg" width="600">

Here I'm using the GND and 5V power provided by the Arduino, and reading the output through the A5 pin (I switched to this pin as it's a pass through on the FlexVolt, and so the Protesis Avanzadas sensor can be used with a FlexVolt shield in place).  The data can be visualized using the Arduino IDE's Serial Plotter.  In simple testing at my forearm I see a resting voltage very close to zero (and not too noisy) and signal jumping up over 1V (see screenshot below).

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/pa-emg-screenshot.png" width="800">

The signal measured here is directly from the sensor, i.e., no filtering or rectification has been applied.  Other sensors (e.g., OYMotion and FlexVolt) use software filtering to smooth the signal.  These operations must be directly implemented electronically on the Protesis Avanzadas sensor.

## Other Points From Jorge

Some of these are specific to his sensor but others may be true of dry electrodes generally or even EMG broadly.

* He has observed difficulties with sweat build up after an hour or so.
* He has used both alcohol and moisturizer as skin preparations to improve signal.
* Their arm is not specifically water-proofed, but he expects it to survive brief rain exposure etc.  This is more that water is unlikely to get into exposed connections.  It will not survive submersion.
* His board has dedicated circuitry to protect from giving the client a shock!
* Either side of the remaining forearm are typical sensor placement locations.

## Experience to Date

The Protesis Avanzadas sensor is very capable and, anecdotally, less prone to noise than the OYMotion sensor.  It doesn't vary widely when placed in open air, has visual feedback with the LEDs and implements some basic signal processing in hardware (i.e., it potentially offloads the Arduino).  However, our one test on our first recipient (Bryan) did not go well and we weren't able to find a usable signal (whereas we did with the FlexVolt and the OYMotion sensor).  We could have potentially done better with better gain adjustment, but an effort certainly was made.  We may want to circle back with Jorge on this, and/or retest Bryan.  Using a purpose built sensor certainly seems like it'd have advantages, but it hasn't definitively outperformed the OYMotion sensor at this point.   