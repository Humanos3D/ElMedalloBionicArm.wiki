## Introduction

Surface EMG (sEMG) appears to be the method of choice for existing robotic prosthetic limbs.  This offers a significant benefit in that we know it can be done to at least a usable standard.  Existing systems (e.g., high-end prosthetic hands and the Myo gesture sensor) also attain significantly more gestures that we are planning to implement.  This document gives a brief description of the leading options, and a pros vs cons comparison.

## Quick Summary

Full details are given below, but the crux is that we have narrowed the choice to the [OYMotion Sensor](https://github.com/enable-medellin/robotic-arm/wiki/The-OYMotion-EMG-Sensor) and the [Protesis Avanzadas sensor](https://github.com/enable-medellin/robotic-arm/wiki/Protesis-Avanzadas-EMG-Sensor).  The Protesis Avanzadas sensor seems generally a little better behaved in terms of noise, and it is also specifically built for our use case.  However it did not do well in our first patient test, while the OYMotion sensor was fine.  We have observed a problematic noise oscillation on the OYMotion sensor though.  **At this point both are valid candidates and should be evaluated further as we progress and gain more experience**.

## Specific Sensors

### [Myoware](https://www.sparkfun.com/products/13723)

This is widely used for robotic hands we’ve looked at (e.g., [Limbitless](https://limbitless-solutions.org) and Oliver’s colleagues’ work) and is reasonable priced.  However it uses stick on electrodes which are likely a non-starter due to cost and difficulty of use.  Additionally, it seems like skin sensitivity is a real concern when wearing the patches for a significant length of time.  An arm using stick-on electrodes is probably not practical.  Note that there are other flavors of the DIY sticker-electrode EMG, but they’ll have the same disadvantages.

### [OYMotion SEN0240](https://www.dfrobot.com/wiki/index.php/Analog_EMG_Sensor_by_OYMotion_SKU:SEN0240?gclid=EAIaIQobChMItLbJ9bqk4AIVA0SGCh1BJQYSEAAYASAAEgJBxfD_BwE)	

This is a dry electrode sensor that comes with signal conditioning electronics.  In theory, these could be mounted in the cuff at patient-specific locations (depending on anatomy and remaining muscle function) and be a fairly seamless interface.  The patient preparation shouldn’t go any further than cleaning the contact site (and shaving, if necessary).  The main question will be whether we can get a reliable signal.  We can use sticker-based sensors as a baseline.  The OYMotion sensor uses three electrodes to generate a single EMG signal.  Signal conditioning is done on a small, arduino-compatible breakout board.

### [Protesis Avanzadas](https://www.protesisavanzadas.co) EMG Sensor

Protesis Avanzadas is located in Medellin and has provided some of their custom sensors.  At first glance the principle seems to be the same as the OYMotion device - 3 dry electrodes of similar size and layout are used.  A difference is that the conditioning electronics are colocated with the electrodes.  Three pins are used by the sensor module (GND, PWR and Signal).  This sensor and the OYMotion seem to be in direct competition - we will want to characterize cost and performance quantitatively.

### [Myo Armband](https://support.getmyo.com/hc/en-us/articles/203398347-Getting-started-with-your-Myo-armband)

An array of dry electrode sensor used for gesture control.  There are 8 signals provided, with each requiring 3 dry electrodes.  This was used in the [MyPo robotic arm project](https://www.thingiverse.com/thing:2409406) but has been recently discontinued.  Price would have likely been prohibitive anyway.


## Comparison

### Pros

**Protesis Avanzadas**
- Local manufacturer will be available for discussions, feedback, etc.
- All electronics are packaged together giving a nice single module and (presumably) minimal noise from the electrode-to-amplifier wiring
- Adjustable amplifier gain must/can be tuned to each patient (also arguably a con)
- Signal conditioning (filtering, rectification, etc.) seems to be carried out electronically, meaning we don't need to implement this on our controller.
- Specifically designed for prosthetics, and tested in that application.  Includes protection for not shocking the patient!
- LEDs give very useful visual feedback on signal levels. 
- Cost probably sustainable at COP 150,000 - 200,000 (low volume estimate from Jorge)

**OYMotion**
- Commercial product available off the shelf
- Potential to wire pads together across sensor boards to create a distributed reference signal
- Very compact electrodes
- Separate amplifier can be placed where it's convenient (c.f., Protesis Avanzadas sensor where we have a comparatively large module to place at the muscle.)
- Ability to customize signal conditioning in software.
- Off-the-shelf component means we may have luck posting questions/problems to online forums
- Reasonable cost at [$US37](https://www.dfrobot.com/product-1661.html)

**Sticker Electrode (e.g., Myoware, FlexVolt)**
- Likely best signal quality due to good skin conduction

**Myo**
- Commercial off-the-shelf product with wide range of gestures
- Open source API (although there have been complaints it's not open enough).

### Cons

**Protesis Avanzadas**
- Single source sensors - subject to risk of Protesis Avanzadas closing or becoming unwilling to cooperate.
- Colocated amplifier results in a comparatively large package, which may be more difficult to place/integrate in the arm.
- Adjustable amplifier gain must/can be tuned to each patient (also arguably a pro)
- No ability to adjust signal conditioning (filtering, rectification, etc.) as it is performed on board.
- Subject to dry electrode concerns regarding sweat, variable skin resistance, etc.
- Could stand to be cheaper.
- Did not perform well in our first recipient test.

**OYMotion**
- Single source sensors - subject to risk of being discontinued.
- Separate amplifier requires wiring to the electrodes, which may introduce noise (unit ships with a fairly long phono-connected cable).
- Requires signal conditioning (filtering, etc.) to be implemented in software.
- Subject to dry electrode concerns regarding sweat, variable skin resistance, etc.
- Have seen some evidence of an oscillation developing in the signal.

**Myo**
- Prohibitively expensive ($300+)
- Discontinued

**Sticker Electrode (e.g., Myoware, FlexVolt)**
- Disposable electrodes are likely cost prohibitive
- Need to replace and/or reconnect stickers every time arm is worn
- High probability that adhesives will result in a skin sensitivity over long term use