# Introduction
This chapter contains a complete list of parts and tools needed/recommended for the assembly of the El Medallo bionic arm.

> Some of the documentation here was copied from the "Printing and Assembly of Kwawu Arm 2.0 Socket Version" pdf which was written by Jacquin Buchanan, the original files can be found [here](http://ocltoolkit.h2020ibus.eu/product/kwawu-socket-design-external-affiliate-product).


# Consumable Parts
**This spreadsheet is the master list for all the consumable components used by the El Medallo, refer to this list often!**

The complete list can be seen at the Google Spreadsheet here: [https://docs.google.com/spreadsheets/d/1J_KElpbI2e2fsmDbo6ZYc0AIcntSwFwn6EK6uJersbk/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1J_KElpbI2e2fsmDbo6ZYc0AIcntSwFwn6EK6uJersbk/edit?usp=sharing). 

If you cannot source some of the electronic components there is an article on [alternative component selection](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/wiki/v1-Replacing-Components). This article also goes over the technical requirements of some of the electronic components in the arm. 

## Key Components Overview
These are the main components needed to make a functioning prototype of the prosthetic, many more small components are needed than this to construct an arm you can deliver to a recipient. This is simply meant to give you an idea of the primary components that go into the bionic prosthetic.

 Picture | Description
-----|---
![alt-text][servo] | 2x MG-996R Servo Motors.
![alt-text][battery] | 2x 18650 Batteries (We recommend 4 so that the patient can charge 2 batteries while using 2 batteries)
![alt-text][EMG] | 2X OY Motion EMG Sensor
![alt-text][beetle] | Arduino Beetle
![alt-text][miscelec] | Misc Electronics. If you are a hobbyist in electronics you many have 
![alt-text][batterycharger] | Battery Charger
![alt-text][fishing] | 40-50 kg Strength Braided Dyneema Fishing Line. This acts as an artificial tendon linking the servo motors to the fingers. 



[servo]: https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Part-Servo.jpg 
[battery]: https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Part-Battery.jpg 
[EMG]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Part-EMG.jpg 
[beetle]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Part-Arduino.jpg 
[miscelec]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Parts-MiscElec.jpg 
[batterycharger]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Part-BatteryCharger.jpg 
[fishing]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Part-FishingLine.jpg 

# Required Tools
 Picture | Description
-----|---
![alt][sandpaper] | Sandpaper for cleaning up parts after printing
![alt][superglue] | Thick CA glue such as Super glue for assembling the forearm and sealing the knots in the fishing line. Two part epoxy can be used to assemble arm pieces.
![alt][phillips] | Phillips head screwdriver to for the servo screws, horns and other bolts. 
![alt][allen] | Hexagonal Allen wrench or Robertson square head drive. Depends if you use metal purchased bolts or the 3d printed bolts.
![alt][scissors] | Sharp knife or scissors to cut the fishing line.
![alt][water] | Pot of hot water for thermoforming.
![alt][solder] | Soldering Iron. This needs to be of a reasonable quality as very cheap soldering irons tend to heat up too much and damage electronic components. 
![alt][multi] | Multimeter. Required to set the voltage converter correctly.
![alt][gluegun] | Hot glue gun for securing electronics. 
![alt][cutter] | Wire cutters
![alt][tape] | Tape, this is used to mark various components and will be useful.
![alt][shaving] | Shaving Kit. If the recipient has a lot of body hair small areas of their arms will need to be shaved for the EMG's to work most effectively. 

[sandpaper]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Sandpaper.jpg
[superglue]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Superglue.jpg
[phillips]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Phillips.jpg
[allen]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-AllenKey.jpg
[scissors]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Scissors.jpg
[water]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Water.jpg
[solder]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Solder.jpg
[multi]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Multimeter.jpg
[gluegun]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-GlueGun.jpg
[cutter]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-WireCutter.jpg
[tape]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Tape.jpg
[shaving]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Razor.jpg

# Recommended Tools
 Picture | Description
---|---
![alt][file] | Small flat file , Small round file , Medium half round file; to clean printed parts.
![alt][toothpick] | Toothpick or similar disposable fine tip to help spread the glue.
![alt][utilityknife] | Utility knife or razor to help clean parts. A sharp razor is helpful to clean “stringing” off the flexible parts.
![alt][pliers] | A pair of needle nose pliers can come in handy.
![alt][heatgun] | A heat gun is very useful for thermoforming. And some leather gloves to handle the hot plastic. (This replaces the required boiling water)
![alt][plasti] | Plasti Dip - clear. I paint this on the fingertips and the entire palm grip area. It is durable when used with the primer.
![alt][thread] | A thread Tap tool is handy. You can always heat a metal bolt and use it to clean the threads in the plastic. But a tapping tool is made to do this. You likely will only need a few sizes.
![alt][epoxy] | 2-Part epoxy, Chloroform (for PLA) or Acetone (foor ABS) to assemble arm pieces if printing in 2 parts. 
![alt][strippers] | Wire strippers. These can be useful and save time if you have difficulty stripping wire with wire cutters. 
![alt][goodsolder] | Temperature adjustable soldering iron.
![alt][solderstation] | Soldering station. With clips to hold components in place, magnifying glass, light etc.

[file]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Files.jpg
[toothpick]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Toothpick.jpg
[utilityknife]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Knife.jpg
[pliers]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Pliers.jpg
[heatgun]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-HeatGun.jpg
[plasti]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Plasti.jpg
[thread]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-ThreadTap.jpg
[epoxy]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Epoxy.jpg
[strippers]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-WireStripper.jpg
[goodsolder]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-GoodSolder.jpg
[solderstation]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-SolderStation.jpg


