# Introduction
This chapter covers the sensor-patient EMG calibration. The calibration aims to find the ideal position for the sesnsors, if possible eliminating any false positive from surrounding noise or other day-to-day movements or false negative signals due to a low trigger threshold. This process can take from 20 minutes upwards, depending on the patient's electrical muscular activity. However, if this activity is poor, stick with the process, as it will be worth it in the end to achieve the correct, desired grip as often as possible. This document assumes you have the [circuitry](v1-Circuitry) completed.

## Overview of Code
This flow diagaram describes the detection algorithm flow for one sensor (written by Bryn Davies), however, the EMG code to be uploaded (edited by Mark Wallbran and Ben Complin) for the EMG detection contains the same Flow for two sensors.
![flow diagram detection algorithm](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/flow%20diagram%20of%20algo.jpg)

Below is a flow diagram of the Octave sensor-patient calibration code (written by Ben Complin) showing the process for one sensor, however, the full callibration code is for two sensors following the same flow.
![Flow diagram of calibration code](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/flow%20diagram%20for%20calibration%20cod.jpg)
# Preparation 
_To be Carried Out Before Patient Arrival_
## Required Software
* Arduino IDE ([Download](https://www.arduino.cc/en/Main/Software)) 
* Arduino Library, [Open Source Filters Package](https://github.com/JonHub/Filters) (click link and Google search how to Download Arduino libraries)
* Microsoft Excel 
* Octave(GUI) ([Download](https://www.gnu.org/software/octave/))
* PuTTY ([Download](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html))

## Required Hardware
* Previously assembled circuitry
* Micro-USB cable
* 2 [OYMotion Sensors](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/wiki/The-OYMotion-EMG-Sensor)
* Shaving Kit

## Loading Code
1. Open the [full code](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/full_release_v1/full_release_v1.ino) in the Arduino IDE.
2. Select the correct flags in the code are set (they appear in the order here as they do in the code):
      * `boolean EMGDebugging = 1;`
      * `boolean lockSwitchDebugging = 0;`
      * `boolean buttonFlag = 0;`
      * `boolean motorFlag1 = 0;`
      * `boolean motorFlag2 = 0;`
      * `boolean sensorType = 1;`
      * `boolean sensorType2 = 1;`
      * `int sensorFlag = 1;`
      * `int sensorFlag2 = 2;`*

_*Sets Sensor Position: 0 for non-use, 1 for bicep and 2 for forearm. However, some patients may not have sufficient muscle activity in these areas and the sensors will require different positions, such as on the pectoral. These position names are the most common optimum combination, if available. However, they are only names and can be changed to suit the patient. If the positioning of the sensor is changed, follow the protocol through, replacing the initial position, e.g. forearm, with the new position e.g. pectoral, whenever it appears._

3. Plug in the Micro-USB cable into the Arduino Beetle and a COM port of your choice.
4. In the IDE, under tools, select the board as 'Arduino Leonardo' and the correct port**, that is connected to the Arduino Beetle. 

_**If computer is not detecting Arduino in the port, try all posible USB cable and COM port combinations. If this fails Open the Device Manager by right clicking “My computer” and selecting control panel. Look under Ports (COM & LPT). You should see an open port named "USB Serial Port". Right click on the "USB Serial Port" and choose the "Update Driver Software" option. Then try again._

5. Press upload and wait for a message in the bottom left corner to say the code has been uploaded.

## Connecting Sensors
1. Attach Sensor 1 to GND, 5V and ther serial connection to A0. With the masking tape and a pen, label it '1'.
2. Attach Sensor 2 to GND, 5V and ther serial connection to A2. With the masking tape and a pen, label it '2'. 

An example photograph is shown below:
![EMG Debugging Setup](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Sensor%20Debugging%20Setup.jpg)


# Initial Sensor Functionality and Positioning
_To be Carried Out Once on Yourself Before Patient Arrival and on the Patient Upon Arrivial_
1. Make the patient feel at home and exlain that this is a test to calibrate the patient's electrical muscle activity to the sesnsors which will control the grip of the Medallo.
2. Ask the patient to contract their bicep comofotably, but strongly, with as Little limb movement as possible. Observe the position with the greatest muscle contraction through feel and sight. Repeat if necessary.
3. Position Sensor 1 here, with the audio cable flowing down the arm, and tighten with the adjustable elasticated strap provided.
4.  Ask the patient to contract their forearm comofotably, but strongly, with as Little limb movement as possible. Observe the position with the greatest muscle contraction through feel and sight. Repeat if necessary.
5. If this position is covered in hair, shave it.
6. Position Sensor 2 here, with the audio cable flowing down the arm, and tighten with the adjustable elasticated strap provided.
![attaching sesnsors](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/applying%20sensors%20.jpg)
7. In the Arduino IDE, under tools, open up the 'Serial Plotter' and wait for 30 seconds for the signal to settle. It should look something like this (don`t worry about the larger, top blue signal looking similar):

![Clean, flat EMG signal viewed in the serial plotter](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/clean%20emg%20signal.jpg) 

If it does, then there is no unwanted noise and you can skip steps 7 and 8.
8. If the Serial Plotter does not look like this and instead looks similar to the screenshot below, there is a noisy signal coming from somewhere.

![Noisy EMG signal when it is supposed to be flat](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/messy%20EMG%20signal.jpg)

9. First check the EMG-skin surface connection. If there is full contact, then this is not the problem. The noise is highly likely to be from a connection issue. So ensure all audi-jack cables and wires are connected properly***.

_***If holding the cables or wires in place significantly reduces the noise dsiplayed, they may need to be Replaced._ 

10. While observing the serial plotter, ask the patient to contract their bicep comofortably, but strongly, with as Little limb movement as posible, wait for two seconds and then do the same with the forearm. You should see a signal that looks like this****:

![EMG signal after contraction at sensor 1 and then sensor 2, as viewed in the serial plotter](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/signal%20from%20sensor%201%20and%202.jpg)

_****However, this is a signal from a healthy volunteer with a fully functional arm, so the patient's may be weaker._

The signals picked up from Sensor 1 and Sensor 2 are shown as the blue and pink wave forms respectively. The orange and black waveforms are the respective transient forms of the EMG signals (rectified and removed the tracked background). Focus on identifying the orange and black waveforms, well apart from any noise, as these are the most important.

11. Take a photo of the sensor positions.

# Calibration
1. Open PuTTY.
2. In the sesión configuration window, select serial, define the COM port correctly (if you are unsure check under tools in the Arduino IDE) and set the speed to 38400.

![PuTTY configuration initial screen where the COM port, serial and rate can be selected. Also where the settings are named and saved in step 4](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/PuTTY%20photo%201cropped.jpg)

3. On the left hand side of the screen, open the logging options. Select All Session output and then click browse and select an appropriate location for your file to be saved and name it 'DataSet1'.

![PuTTY screen two where the logging settings are set and the data name and folder is selected](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/PuTTY%20photo%202cropped.jpg)

4. Using the left hand menu, navigate back to the original session window, under saved sessions, name the session 'sensor calibration' and press save.

5. Inform the patient, that when indicated, the following **movements** needs to be carried out **six** times, no more and no less:

* Contract bicep comorfotably, but strongly, trying to create a signal at the sesnsor, with as little limb movement as possible.
* Wait for one second.
* Contract forearm comofortably, but strongly, trying to create a signal at the sesnsor, with as little limb movement as possible.
* Wait for one second.
* Move limb, without focusing on contracting the muscles, up and down.
* Wait for one second.

6. Press open on the PuTTY session and instruct the patient to begin the calibration movements. Help them count through the six repetitions. 
7. Close the PuTTY window. 
8. Open the saved data with Excel.
9. Delete rows from the top and bottom of the data containing letters or that are incomplete. 
10. Save the new file as a CSV (comma separated values) file in the same folder as before.
11. Open the [Calibration Code](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/Development%20files/EMG%20Callibration%2C%20Octave) in Octave(GUI). For those new to Octave, the window layout is shown below:

![Octave window with useful labelled sections](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/octave%20window.jpg)
 
12. In the Octave file explorer, open the folder with the data saved as the CSV.
13. In line 1 of the code, edit 'myfilename.csv' to 'DataSet1.csv'.

`arduinodata = dlmread ('myfilename.csv',';',0,0); %importing data`

14. In the command window, type 'pkg load signal' and press enter.
15. Press run. A box will appear, and simply click 'add to path'.
16. A graph will appear with the trasnsient signal from Sensor 1 plotted in blue and the transient signal from Sensor 2 plotted in red. There is an example shown below. Here is a good opportunity to ensure the signal is still relatively noise free, with six peaks in each color (twelve in total) rising above the noise clearly. 

![Octave Plot](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/plot.jpg)

17. Minimise the graphs and look at the command window. Here the error messages relating to the signal are displayed if there are any. If there are errors check their meaning below and which sensor they refer to:
* **ERROR 1**: More than the desired 6 contraction peaks have been detetced, The contraction signal is not strong enough to differentiate from general movements or other noise. These false positives will cause the hand to open/close at an undesired time. Try again with this position, stressing the importance of strong, consistent contractions. If the same error appears try a different position. However, if this is the only posible sensor location, and when observing the graph there are only 7/8 peaks then continue at your own risk and warn the patient of the error and what it physically means for the Medallo.
* **ERROR 2**: Some peaks have been detected, but less than six. This is a sign of inconsistent contractions where some are too weak to be differentiated from surrounding noise. This will mean the hand will not always open/close when desired. Try this position again but stress the importance of strong, consistent contractions. If the error code appears again, try another position. However, not many risks come with this error code except frustration, therefore if there are four or more peaks observed on the graph and this is the only available position, continue with this sesnsor position. Inform the patient of the posible frustrations. 
* **ERROR 3**: This position cannot be used as the peaks are lost in the surrounding noise and undesired signals. Change positions and try again.
* **ERROR 4**: This sensor is picking up signals desired for the other sensor. This will result in incorrect grip selection. Move the sensor in the error message and try again.
18. Note down the specific error code for each sesnsor if necessary and record the treshold and rise times**** for sensor 1 and 2.

_****The rise times have been constant thus far, remaining at 2ms for the OYMotion sensors. However, this may differ if other sensors are being trialled._

19. If ERROR 1 or ERROR 2 occur more than once, look at the recorded plots. If the noise level is below some distinct peaks that are not being discriminated from the rest of the signal, observe a clear value between the noise level and the peaks. On lines 23 and and 24 of the code (shown below), change peakfilter1 and peakfilter 2 to this inbetween value.
* `[peakVal, locVal] = findpeaks(arduinodata(:,4),'MinPeakDistance',500,'MinPeakHeight',peakfilter1);
`
* `[peakVal2, locVal2] = findpeaks(arduinodata(:,8),'MinPeakDistance',500,'MinPeakHeight',peakfilter2);
`

An example of this is seen in the Octave plot above. The blue signal has some distinct peaks that weren't identified as peaks. At y=0.13 (the value can be detected by hovering over the graph with the mouse at different positions), there is clearly no noise and some peaks that have not been detected. peakfilter1 and peakfilter2 were Replaced with 0.13 and more peaks were detected.

20. Repeat the process, saving the PuTTY data as 'DataSet2' and again as 'DataSet3', While changing the file name in the dirst line of the Octave code appropriately. If you are repeating the process after moving the sensor, esnsure you take a photo of the new sensor positions and write down which location goes with the corresponding threshold and rise times.
 
21. After recording three results in the same position (wihout any error codes or if you are happy with a minimal error from the error codes), use the minimum rise time and the median threshold (as it appears, because the units are correct) from each sesnsor and input it into the Arduino code in the correct position. 

For sensor 1:
* `float threshold_oy_bicep = .25;`
* `float rise_time_oy_bicep = 2;`

For sensor 2:
* `float threshold_oy_forearm = .32;`
* `float rise_time_oy_forearm = 2;`
21. Save the code with the new thresholds and you are ready to [load the final code](v1-Loading-Code).