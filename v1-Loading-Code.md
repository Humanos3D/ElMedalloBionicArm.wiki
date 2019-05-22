# Introduction
This chapter will cover setting of all parameters and programming of the Arduino micro controller for the arm. Coding experience is not necessary.

# Code overview
[Insert word flow chart showing how each of the functions in the code interact]

# Preparing code
The Arduino code can be found [here](https://github.com/enable-medellin/robotic-arm/blob/master/full_release_v1/full_release_v1.ino).

## Opening Arduino IDE

We recommend loading the code on using the official Arduino IDE.

The download link can be found [here](https://www.arduino.cc/en/Main/Software).

The code when opened in the IDE should look something like this:

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-ArduinoIDE.png">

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

### Debugging Mode

These parameters can be set to high to enable system debugging messages over the Serial port.
When they are set to 1 (high), the debugging messages will print.

The EMGDebugging mode will be used when [calibrating the EMG sensors for each patient](https://github.com/enable-medellin/robotic-arm/wiki/v1-EMG-Calibration).

They should both be set to 0 for the arm to be functional.

```// Debugging options - 1 to show signals over serial interface (to viewed by Serial Monitor or Serial Plotter)
boolean EMGDebugging = 0;
boolean lockSwitchDebugging = 0;
```

 Mode | Description
---|---
EMGDebugging | Enables printing of 4 variables for each sensor. The 4 variables are:
. | emg_signal = The filtered analogue sensor data
. | state = The processed binary state of the signal
. | background = The background sensor level
. | transient_signal = The transient component of the signal (emg_signal - background).
lockSwitchDebugging | Enables printing of counter used for debouncing of the lock switch.

### Servo Constants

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

Please find below a table detailing the constants that you will need to change in order to calibrate each hand.
For each constant we have given a value that you can start with.

You may want to change these values to calibrate:
- How far the hand opens and closes for each grip type.
- Relative times for which each finger closes. 

 Constant | Description | Value
---|---|---
OPEN_POS | The open position (deg) of Servo Motor 1. | 0
CLOSED_POS_GRIP1 | The closed position (deg) of Servo 1 in Grip 1. | 180
CLOSED_POS_GRIP2 | The closed position (deg) of Servo 1 in Grip 2. | 180
OPEN_POS2 | The open position (deg) of Servo 2. | 180
CLOSED_POS2_GRIP1 | The closed position (deg) of Servo 2 in Grip 1. | 0
CLOSED_POS2_GRIP2 | The closed position (deg) of Servo 2 in Grip 2. | 0
DELAY_TIME_GRIP1 | Delay-time (ms) between Servo 1 and Servo 2 for Grip 1. | 300
DELAY_TIME_GRIP2 | Delay-time (ms) between Servo 2 and Servo 1 for Grip 2. | 300
SERVO_TIMEOUT_TIME | Time (ms) after which motors will time out (to save power and prevent crushing objects). | 1500

### Setup Parameters

These parameters are used to:
- Activate and disactivate motors
- Change sensor types, sensors positions
- Activate the lock switch
- Toggle input between the EMG sensors and the debugging button

```// Setup parameters
boolean buttonFlag = 0; // 0 to use EMG sensors; 1 to use button
boolean lockSwitchFlag = 1; // 0 to have lockswitch toggle between which EMG signal the button simulates; 1 to use lockswitch as a lock switch
boolean motorFlag1 = 1; // 0 to disable motor; 1 to enable
boolean motorFlag2 = 1; // 0 to disable motor; 1 to enable
boolean sensorType = 1;                   // 0 for Protesis Avanzada; 1 for OYMotion
boolean sensorType2 = 1;                   // 0 for Protesis Avanzada; 1 for OYMotion
int sensorFlag = 2;                    // 0 to disable sensor; 1 for bicep; 2 for foreearm
int sensorFlag2 = 1;                   // 0 for disable sensor; 1 for bicep; 2 for forearm
```

Please find below an explanation of each parameter and recommended values for them.

 Parameter | Description | Value
---|---|---
buttonFlag | 
lockSwitchFlag | 
motorFlag1 | 
motorFlag2 | 
sensorType | 
sensorType2 | 
sensorFlag | 
sensorFlag2 | 

### EMG Parameters

Advice for determining the EMG parameters can be found [here](https://github.com/enable-medellin/robotic-arm/wiki/v1-EMG-Calibration)

## Loading code onto the Arduino
Once you have your code prepared you can load it onto the Arduino. 
1. Connect the Arduino Beetle to your computer using a USB cable. 
2. Choose Tools→Board→Leonardo to find your board in the Arduino menu. This changes how the program compiles to ensure it will work correctly for any particular arduino.
3. Choose the correct serial port for your board. Choose Tools→Serial Port→comX and select the port marked with an arduino connected. In Windows the arduino should appear automatically in this list, if it does not try unplugging and plugging it back in. 
4. Click the Upload button. This is the button that points to the right in the bottom of the Arduino IDE. You can also use the keyboard shortcut Ctrl+U for Windows.

To test the code you can wire everything up by breadboard as suggested [here](v1-Circuitry#breadboarding) or test your already finished circuit.