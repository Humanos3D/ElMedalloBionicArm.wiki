# Introduction
This chapter will cover setting of all parameters and programming of the Arduino micro controller for the arm. Coding experience is not necessary.

# Editing code
The Arduino code can be found [here](https://github.com/enable-medellin/robotic-arm/blob/master/full_release_v1/full_release_v1.ino).

## Setting parameters

### Pins
`// Define pins

#define servoPin 9

#define servoPin2 11

#define lockSwitchPin 10

#define buttonPin A1

#define sensorPin A0          // EMG sensor 1, corresponds to servo 1 closing first

#define sensorPin2 A2         // EMG sensor 2, corresponds to servo 2 closing first`

 Parameter | Description
---|---
Parameter #1 | Description #1
Parameter #2 | Description #2
Parameter #3 | Description #3
Parameter #4 | Description #4

Get EMG parameters from [here](https://github.com/enable-medellin/robotic-arm/wiki/v1-EMG-Calibration)

## Loading code onto the Arduino
Once you have your code prepared you can load it onto the Arduino. 
1. Connect the Arduino Beetle to your computer using a USB cable. 
2. Choose Tools→Board→Leonardo to find your board in the Arduino menu. This changes how the program compiles to ensure it will work correctly for any particular arduino.
3. Choose the correct serial port for your board. Choose Tools→Serial Port→comX and select the port marked with an arduino connected. In Windows the arduino should appear automatically in this list, if it does not try unplugging and plugging it back in. 
4. Click the Upload button. This is the button that points to the right in the bottom of the Arduino IDE. You can also use the keyboard shortcut Ctrl+U for Windows.

To test the code you can wire everything up by breadboard as suggested [here](v1-Circuitry#breadboarding) or test your already finished circuit. 