## Introduction

Jorge from Protesis Avanzadas has loaned us a few of their EMG sensors to try out.  Depending on performance and cost, these may be a viable sensor to include in our robotic arm.  In contrast to the OYMotion sensor, the differential amplifier is implemented in a board colocated with the dry electrodes.  This potentially has advantages for signal quality.

## Physical Description and Pins

The sensors and electronics are housed in a nice little printed case, as shown below.

**Protesis Avanzadas Sensor - Front (Left) and Back (Right)**

<img src="https://raw.githubusercontent.com/wiki/enable-medellin/robotic-arm/images/pa-emg-front.jpg" width="300">
<img src="https://raw.githubusercontent.com/wiki/enable-medellin/robotic-arm/images/pa-emg-back.jpg" width="300">

The front side of the sensor includes three dry electrodes, while the back has a screw to adjust the gain of the differential amplifier, and three LEDs to give an easy visualization of the signal.

The three pins are for power (+5V on center pin, GND on pin furthest from the gain adjustment screw) and signal (pin closest to the adjustment screw.

We have also looked inside the sensor and confirmed what you'd expect.  I.e., the pin furthest from the adjustment screw is connected to what appears to be a ground plane, the center pin connects to many components (consistent with powering them), and the pin closest to the screw connects to two components (generally consistent with an amplifier output).

<img src="https://raw.githubusercontent.com/wiki/enable-medellin/robotic-arm/images/pa-emg-open1.jpg" width="300">
<img src="https://raw.githubusercontent.com/wiki/enable-medellin/robotic-arm/images/pa-emg-open2.jpg" width="300">

## Functionality So Far

0-4.2V

LEDs go, but not finding usable signal.