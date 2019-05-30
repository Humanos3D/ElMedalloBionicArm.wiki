# Introduction

This page covers the process of scanning the recipients forearm residual and measuring them for the fit of the prosthetic. 

> Some of the documentation here was copied from the "Using OpenSCAD to Render Kwawu Arm 2.0 - Socket_Version" pdf which was written by Jacquin Buchanan, the original files can be found [here](http://ocltoolkit.h2020ibus.eu/product/kwawu-socket-design-external-affiliate-product).

# Assessing EMG Viability 

First time you should make sure you have the Breadboard, Arduino (can be any Arduino, we used an Uno) and EMG's. You can then use this circuit to test that the EMG's work for your specific patient. First follow the instructions from the [Loading Code chapter](v1-Loading-Code) and then the [EMG Calibration chapter](v1-EMG-Calibration). *Make sure to do this before constructing the arm* as there is a change that the EMG signals from the patient won't be strong enough to work reliably.

 <img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-PatientInfo-BreadBoardEMGViability.png" height="500"> 

# Measuring Your Recipient

There are several measurements you will need from the recipient. The circumference measurements you will want to make on the residual arm. The Forearm Length and Hand Width you will make on the intact arm, if the recipient does not have an intact arm find someone with a similar build and base the measurements off them. All measurements are in millimeters.

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Documentation-PatientInformation-ArmMeasurements.jpg" height="500"> 

**Bicep Circumference**: Measured around the upper arm at is thickest point. Measured on the residual arm being fitted with the prosthesis.

**Forearm Circumference**: Measured around the forearm at its thickest point. Measured on the residual arm being fitted with the prosthesis.

**Forearm Length**: Measured from the elbow crease the the wrist crease. Measured on the intact arm. If needed you can increase or reduce the length of the arm by 5-10% and it will not be noticeable. Aim to have the arm close to 230mm as this allows space for all the electronics while reducing the moment (Force x Distance) applied to the recipients residual. 
 
# 3D Scanning the Residual Limb

> This 3D scan may be appropriate to create a prosthetic socket but this will not be covered in this guide. We are creating a form fitting insert that performs a similar function to the velcro straps covered by many enable mechanical arms. Please read the full disclaimer [here](https://github.com/enable-medellin/robotic-arm/wiki/v1-Form-Fitting-Insert#disclaimer).

For this process we used the [Structure Scanner](https://structure.io/), but any 3D sufficiently high quality scanner can be used. For a different  though the process might change. There are even ways to make an xbox kinect work as a 3D scanner (though this may be fiddly and produce poor results). 

### Required Hardware and Tools:
Hardware: 
- Structure Scanner
- Iphone/Ipad (with corresponding scanner mount)
- Permanent
- Tape Measure

### Required Software:
* Skanect Scanner app 
* Skanect Calibrator app (For the initial calibration of the Structure Scanner to the camera on your device. You can follow the instructions in the app. 
* Skanect Computer Software Package
    * All downloaded (at a cost) [here](https://skanect.occipital.com/).

### Conditions
* A spacious, well lit (with natural light) room, with a chair positioned in the centre.
* No background movement.
* Much easier with two people carrying out the can on the patient, however not crucial.

### Method

1. Open the Calibration app (circled in the photo below) and follow the self-explanitory instructions.
![ipad1](https://github.com/enable-medellin/general/blob/master/wiki_images/1ipad.jpg)
1. Take a measurement from the patient's elbow crease to the end of the stump.
1. Mark a clear line in permenant marker at the elbow crease (this will be a clear point to take a measurement from in meashmixer to check if the scale is correct).
1. Seat the patient on the chair. 
1. Position the patient's residual limb where:
    1. The patient can hold it comfortably for an extended period of time without tiring or moving. 
    1. The target surfaces for the socket, and therefore the scan, can be rotated round easily without the technician constorting into difficult positions (e.g. crawling beneath the residual limb).
From our scanning experience, the optimal position for this is held directly upwards as the weight of the arm is supported through the shoulder. If needed, the limb can be supported by the second thechnician's hands in a clasping grip around the part of the limb closest to the shoulder.
1. Open skanect scan app on the iPad (circled in the photo above).
1. Open skanect software on computer. 
1. Ensure the settings in the 'prepare' window are as shown below and select an appropriate file path to save the scan:
![comp1](https://github.com/enable-medellin/general/blob/master/wiki_images/1comp.jpg)
1. Go to the record window on the computer and set the delay (top left) to 3 seconds.
1. Select 'UPLINK' on the right hand side. The computer and the iPad should now show the same screen. 
1. Aim the iPad camera at the residual limb and to a distance where it appears Green on both screens (shown below, first on the iPad and then on the computer screen):
![ipad2](https://github.com/enable-medellin/general/blob/master/wiki_images/2ipad.jpg)
![comp2](https://github.com/enable-medellin/general/blob/master/wiki_images/2comp.jpg)
1. Press Rec. on the iPad. Both screens will change to this:
![ipad3](https://github.com/enable-medellin/general/blob/master/wiki_images/3ipad.jpg)
![ipad4](https://github.com/enable-medellin/general/blob/master/wiki_images/3comp.jpg)
1. Move around the patient, capturing every angle of the desired residual limb by:
    1. Moving in a full circle around the patient one step at a time, in robotic-like movements, so that it is easy to move back to the previous position of the software instrcuts you to.
    1. Pausing for three seconds (count to three), this corresponds to the three second delay set earlier, after each movement. 
    1. Ensuring as much of the residual limb is imaged in Green at all times.
    1. If the software begins to lag, does not load the next position or the FPS fall dramitcally (shown by a 'slow' apeearing next to the current FPS rate at the bottom middle of the computer screen - see photograph), waiting patiently as it will sort itself out.
    1. Maintaining equal distance from the limb at all times where possible.
    1. Avoiding background movement.
    1. Avoiding any movement from the patient's residual limb (MOST IMPORTANT).
1. When you have captured every angle of the residual limb, press STOP on the iPad. 
1. Wait for the computer to process the 3D scan (this may take a few minutes). 
1. Check for holes (which occur due to an incomplete scan) and deformities (which occur due to movement).
1. If there are big holes or deformities on the part of the residual limb that is required for the socket, delete the scan and take another one following the same procedure. However, if it is perfect (very small holes that don't edit the Surface shape of the residual limb are okay and can be filled in later) then carry on with the next steps.
1. Go to the process window and under the 'colorize' tab, input the parameters shown in the photo below and press Run.
![comp4](https://github.com/enable-medellin/general/blob/master/wiki_images/4comp.jpg)
1. Go to the Share window and under the 'export model' tab, select OBJ (NOT PLY) and input the other parameters as shown in the photo below and press export.
![comp5](https://github.com/enable-medellin/general/blob/master/wiki_images/5comp.jpg)
1. Your scan will look similar to this when you open it in Meshmixer when creating the [form fitting insert](https://github.com/enable-medellin/robotic-arm/wiki/v1-Form-Fitting-Insert).
![finalscanrobarm](https://github.com/enable-medellin/general/blob/master/wiki_images/2019-05-30.jpg)


Before you begin scanning, clearly and accurately mark out all the relevant anatomy of the patient’s residual limb. This allows you to accurately modify the 3D model later on. 
Refer to this article on [Anatomy of the Elbow for e-NABLErs](https://docs.google.com/document/d/12To0gM6TY2hzxI2KuGfBxE8_ESJ8NGhvxhxpWVezP_M/edit?usp=sharing) for how to position and mark the residua

