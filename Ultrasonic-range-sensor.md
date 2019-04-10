# Ultrasonic range finder 

## Motivation 
Many of the patients that e-NABLE Medellin aims to help have suffered limb loss due to landmine incidents. As a result, a large proportion are left blind or partially blind. The standard mechanical arms are not then able to aid the patient in becoming self sufficient and independent as they cannot feel or see the object they want to pick up. We therefore aim to create an object detection and feedback system. 

## Aim
Create a distance detection and audio feedback system for visually impaired amputees:
* Test SRF01 range finder.
* Create script and associated circuitary, using the range finder and feedback system.
* Create usable circuitary, taking into account size, cost & power 
* Incorporate design into Unlimbited arm, considering waterproofing. 

## SRF01 Range Finder Test

The SRF01 range finder was chosen as it is reasonably priced, much smaller than most other distance sensors available and can detect distances as low as 0cm. It can be purchased [here](https://www.robotshop.com/en/devantech-srf01-ultrasonic-range-finder.html). The SRF01 range finder pulses ultrasonic waves and using the speed of sound and speed-distance-time equations, calculates the distance of the closest object. It has a serial pin for output and input signals and a full description of the sensor can be found [here](https://www.robot-electronics.co.uk/htm/srf01tech. The sensor and it’s pin attachments can be seen below:

![SRF01 Sensor ](https://github.com/enable-medellin/general/blob/master/wiki_images/4E7455C2-9971-443E-AD04-A6102C7CED3A.png)

The SRF01 performed well in the tests, with consistent readings. Here is [the test code](https://github.com/enable-medellin/robotic-arm/blob/master/SRF01test.ino) used for the sensor. The sensor was connected to GRND, 5V and D5 pins on an Arduino Uno during the tests. 

Note that whenever a range is recorded, a message stating ‘locked’ or ‘unlocked’ precedes it. The range finder has a standard mode, recording from 18cm to 600cm and an advanced mode from 0cm to 600cm. The advanced mode is much more appropriate for our purpose and is the factory setting so you don’t have to change anything. However, to be able to record reliable readings below 18cm, the transducer must lock (hence the ‘locked’ or ‘unlocked’ message). The transducer locks after taking five readings over 30cm. In testing, the transducer rarely becomes unlocked and usually locks itself shortly after, so this should not be an issue when used by a patient. However, if further testing proves this to be incorrect, an LED could be incorporated to the final design to signify an unlocked transducer, easily locked and therefore rectified by taking five readings over 30cm. 

## Distance Detection and Audio Feedback 

The idea is to have the range finder detect the distance of a nearby object and have a buzzer beep with varying delay intervals between, depending on the distance (A decreasing distance corresponds to a decreasing delay interval). A button is also required to turn off the system to save power and cut the beeping, which could otherwise become very annoying. The first attempt at the script can be viewed [here](https://github.com/enable-medellin/robotic-arm/blob/master/SRF01_sensor_first_attempt.ino). 

The circuitary setup is shown below: 

![Initial circuitary ](https://github.com/enable-medellin/general/blob/master/wiki_images/7EDC2D6C-8F9C-463E-B242-71EA380FAA28.jpeg)

The SRF01 sensor is connected to 5V, GND and D5
The piezo buzzer is connected to GND (short pin) and D4 via a 220ohm resistor (long pin).
The push button is connected to GND, via a 10kohm resistor, and D2 through the same pin and to 5V through another.
The power supply will require the Vin and GRD pins.


### Problems Encountered

After working adequately with this setup for some time, I have encountered a problem. The SRF01 sensor functions as expected for a few minutes and then suddenly becomes locked on one ‘range’ value and cannot detect ranges above this value. This value has not been consistent and has varied at different values from 0cm to 2cm. This also happened when using the test code once again, so it is solely down to the script created here. I am in the process of trying to resolve the issue. 

## Usable Circuitary

The Arduino Beetle appears to be a suitable microprocessor replacement for the Arduino Uno and can be purchased [here.](https://www.dfrobot.com/product-1075.html).
A 3.7V, ~2000mAh battery meets the requirements for 12hour constant use, with maximum current draw from all devices. This requires a step-up voltage regulator to increase the voltage output to 5V (bought at bigtronica for $6000 COP).

To do: Create functional strip board

## Incorprating into Unlimbited Arm

### Initial Device Positioning

The hand space is sufficient to fit the microprocessor, circuitary and battery pack. Thus far, I have just roughly cut holes that I think suitable for positioning of the button (where it cannot easily be knocked but can be easily accessed), sensor (position of most contact when picking up an object) and buzzer (closest to the patient’s ear, without the connecting wires moving during movement of the arm):

![Initial device positioning ](https://github.com/enable-medellin/general/blob/master/wiki_images/5E4383E1-1C4D-4BC0-B2C6-24B8F58266C3.jpeg)

### Casing for Microprocesor, battery pack and all connections

CAD design when strip board is ready. Ensure waterproof and access to batteries.

### Edit Unlimbited CAD files 

CAD work on exiting files to incorporate casing and devices etc.