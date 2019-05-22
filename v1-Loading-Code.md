# Introduction
This chapter will cover setting of all parameters and programming of the Arduino micro controller for the arm. Coding experience is not necessary.

# Editing code
The Arduino code can be found [here](https://github.com/enable-medellin/robotic-arm/blob/master/full_release_v1/full_release_v1.ino).

## Setting parameters

### Pins - Optional
If you follow our recommended component list and circuit diagram than this will not need to be changed.

If you do choose to change the pin layout, then you will need to modify the [circuit diagram](https://github.com/enable-medellin/robotic-arm/wiki/v1-Circuitry) to correspond to your new layout.

```// Define pins
#define servoPin 9
#define servoPin2 11
#define lockSwitchPin 10
#define buttonPin A1
#define sensorPin A0          // EMG sensor 1, corresponds to servo 1 closing first
#define sensorPin2 A2         // EMG sensor 2, corresponds to servo 2 closing first
```

### Servo Constants
Some of the constants in the below code may need to be modified for each hand to ensure that the hand is opening and closing on both grips to the desired amount.

```// Set constants
const int OPEN_POS = 0;
const int CLOSED_POS_GRIP1 = 180; // Motor angles in degrees
const int CLOSED_POS_GRIP2 = 180;
const int OPEN_POS2 = 180;
const int CLOSED_POS2_GRIP1 = 0;
const int CLOSED_POS2_GRIP2 = 0;
const int DELAY_TIME_GRIP1 = 300;  // Delay in milliseconds
const int DELAY_TIME_GRIP2 = 300;
const int SERVO_TIMEOUT_TIME = 1500; // Time after which the servos will stop trying to turn and the arm will be available for another grip
const int lockSwitchDelayTime = 20; // Lockswitch debouncing constants
const int lockSwitchCounterLimit = 30; // Lockswitch debouncing constants
```
 Constant | Description | Calibration
---|---|---
OPEN_POS | The angle (in degrees) that Servo Motor #1 will turn to when the hand is opened. | Recommended to start as 0 degrees and modify as necessary.
CLOSED_POS_GRIP1 | The angle (in degrees) that Servo Motor #1 will turn to when the hand is closed in Grip #1. | Recommended to start as 180 degrees and modify as necessary.
CLOSED_POS_GRIP2 | The angle (in degrees) that Servo Motor #1 will turn to when the hand is closed in Grip #2. | Recommended to start as 180 degrees and modify as necessary.
OPEN_POS2 | The angle (in degrees) that Servo Motor #2 will turn to when the hand is opened. | Recommended to start as 180 degrees and modify as necessary.
CLOSED_POS2_GRIP1 | The angle (in degrees) that Servo Motor #2 will turn to when the hand is closed in Grip #1. | Recommended to start as 0 degrees and modify as necessary.
CLOSED_POS2_GRIP2 | The angle (in degrees) that Servo Motor #2 will turn to when the hand is closed in Grip #2. | Recommended to start as 0 degrees and modify as necessary.
DELAY_TIME_GRIP1 | 
DELAY_TIME_GRIP2 | 
SERVO_TIMEOUT_TIME | 

### EMG Parameters

Advice for determining the EMG parameters can be found [here](https://github.com/enable-medellin/robotic-arm/wiki/v1-EMG-Calibration)

## Loading code onto the Arduino
Once you have your code prepared you can load it onto the Arduino. 
1. Connect the Arduino Beetle to your computer using a USB cable. 
2. Choose Tools→Board→Leonardo to find your board in the Arduino menu. This changes how the program compiles to ensure it will work correctly for any particular arduino.
3. Choose the correct serial port for your board. Choose Tools→Serial Port→comX and select the port marked with an arduino connected. In Windows the arduino should appear automatically in this list, if it does not try unplugging and plugging it back in. 
4. Click the Upload button. This is the button that points to the right in the bottom of the Arduino IDE. You can also use the keyboard shortcut Ctrl+U for Windows.

To test the code you can wire everything up by breadboard as suggested [here](v1-Circuitry#breadboarding) or test your already finished circuit. 