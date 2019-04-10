# Ultrasonic range finder 

## Motivation 
Many of the patients that e-NABLE Medellin aims to help have suffered limb loss due to landmine explosions. As a result, a large proportion are left blind or partially blind. The standard mechanical arms are not then able to help the patient become more self sufficient as they cannot feel or see the object they want to pick up. We therefore aim to create an object detection and feedback system. 

## Aim
Create a distance detection and audio feedback system for visually impaired amputees:
* Test SRF01 range finder.
* Create script and associated circuitary, using the range finder and feedback system.
* Create usable circuitary, taking into account size, cost & power 
* Incorporate design into Unlimbited arm, considering waterproofing. 

## SRF01 Range Finder Test

The SRF01 range finder was chosen as it is reasonably priced and much smaller than most other distance sensors available. It can be purchased [here](https://www.robotshop.com/en/devantech-srf01-ultrasonic-range-finder.html). The SRF01 range finder pulses ultrasonic waves and using the speed of sound and speed, distance, time equations, calculates the distance of the closest object. It has a serial pin for output and input and a full description of the sensor can be found [here](https://www.robot-electronics.co.uk/htm/srf01tech.htm). 

![SRF01 range finder ](https://www.dfrobot.com/wiki/images/c/cd/SRF01_ultrasonic_sensor_2.png)

![SRF01 range finder ](https://www.dfrobot.com/wiki/images/6/6b/SRF01_ultrasonic_sensor_1.png)

The SRF01 performed well in the tests, with consistent readings. Here is [the test code ](https://github.com/enable-medellin/robotic-arm/blob/master/SRF01test.ino) used for the sensor. The sensor was connected to GRND, 5V and D5 pins on an Arduino Uno during the tests. 

Note that whenever a range is recorded, a message stating ‘locked’ or ‘unlocked’ precedes it. The range finder has a standard mode, recording from 18cm to 600cm and an advanced mode from 0cm to 600cm. The advanced mode is much more appropriate for our purpose. This is the factory setting and you don’t have to change anything. However, to be able to record reliable readings below 18cm, the transducer must lock (hence the ‘locked’ or ‘unlocked’ message). The transducer locks after taking five readings over 30cm. In testing, the transducer rarely becomes unlocked and should not be an issue when used by a patient. However, if further testing proves this to be incorrect, an LED could be incorporated to the  final to signify an unlocked transducer, easily locked by taking five readings over 30cm. 

## Distance Detection and Audio Feedback 

The idea is to have the range finder detect the distance of a nearby object when directed at it and have a buzzer beep with varying delay intervals between, depending on the distance (decreased distance corresponds to decreasing delay interval). A button is also required to turn off the system to save power and cut the beeping, which could otherwise become very annoying. The first attempt at the script can be viewed [here.](https://github.com/enable-medellin/robotic-arm/blob/master/SRF01_sensor_first_attempt.ino). 

The circuitary setup is shown below: 

The SRF01 sensor is connected to 5V, GND and D5
The piezo buzzer is connected to GND (short pin) and D4 via a 220ohm resistor (long pin).
The push button is connected to GND via a 10kohm resistor and D2 through one pin and to 5V through another.
The power supply will require the Vin and GRD pins.

### Problems Encountered

After working adequately with this setup for some time, I have encountered a problem. The SRF01 functions as expected for a few minutes and then suddenly becomes locked one one range value and cannot detect ranges above this value. This value has not been consistent. This also happened when using the test code once again, so it is solely down to the script created here. I am in the process of trying to resolve the issue. 

## Usable Circuitary

The Arduino Beetle appears to be a suitable microprocessor replacement for the Arduino Uno and can be purchased [here.](https://www.dfrobot.com/product-1075.html).
A 3.7V, ~2000mAh battery meets the requirements for 12hour constant use, with maximum current draw from all devices.

## Incorprating into Unlimbited Arm

The hand space is sufficient to fit the microprocessor, circuitary and battery pack. Thus far, I have just roughly cut holes that I think suitable for positioning of the button, sensor and buzzer:

