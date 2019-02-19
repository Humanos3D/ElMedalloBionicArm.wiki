## Introduction

Surface EMG (sEMG) appears to be the method of choice for existing robotic prosthetic limbs.  This offers a significant benefit in that we know it can be done to at least a usable standard.  Existing systems (e.g., high-end prosthetic hands and the Myo gesture sensor) also attain significantly more gestures that we are planning to implement.  

## Specific Sensors

### [Myoware](https://www.sparkfun.com/products/13723)

This is widely used for robotic hands we’ve looked at (e.g., [Limbitless](https://limbitless-solutions.org) and Oliver’s colleagues’ work) and is reasonable priced.  However it uses stick on electrodes which are likely a non-starter due to cost and difficulty of use.  Additionally, it seems like skin sensitivity is a real concern when wearing the patches for a significant length of time.  An arm using stick-on electrodes is probably not practical.  Note that there are other flavors of the DIY sticker-electrode EMG, but they’ll have the same disadvantages.

### [OYMotion SEN0240](https://www.dfrobot.com/wiki/index.php/Analog_EMG_Sensor_by_OYMotion_SKU:SEN0240?gclid=EAIaIQobChMItLbJ9bqk4AIVA0SGCh1BJQYSEAAYASAAEgJBxfD_BwE)	

This is a dry electrode sensor that comes with signal conditioning electronics.  In theory, these could be mounted in the cuff at patient-specific locations (depending on anatomy and remaining muscle function) and be a fairly seamless interface.  The patient preparation shouldn’t go any further than cleaning the contact site (and shaving, if necessary).  The main question will be whether we can get a reliable signal.  We can use sticker-based sensors as a baseline.  The OYMotion sensor uses three electrodes to generate a single EMG signal.  Signal conditioning is done on a small, arduino-compatible breakout board.

### Local Dry EMG

A local prosthetic company has provided some of their custom sensors.  At first glance the principle seems to be the same as the OYMotion device - 3 dry electrodes of similar size and layout are used.  A difference is that the conditioning electronics seems to be colocated with the electrodes.  Three output pins are provided (GND, PWR and Signal?) but this is largely a black box to us at this point.  It’s probably worth opening one up and seeing what’s inside.  This sensor and the OYMotion seem to be in direct competition - we may want to characterize cost and performance quantitatively.

### [Myo Armband](https://support.getmyo.com/hc/en-us/articles/203398347-Getting-started-with-your-Myo-armband)

An array of dry electrode sensor used for gesture control.  There are 8 signals provided, with each requiring 3 dry electrodes.  This was used in the [MyPo robotic arm project](https://www.thingiverse.com/thing:2409406) but has been recently discontinued.  Price would have likely been prohibitive anyway.