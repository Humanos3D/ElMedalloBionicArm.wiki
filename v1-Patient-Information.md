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

### Tools needed:
Hardware: 
- Structure Scanner
- Iphone/Ipad (with corresponding scanner mount)
- Erasable Marker
- Ruler

### Software 

Iphone/Ipad Applications: 
- Scanner 
- Calibrator (For the initial calibration of the Structure Scanner to the camera on your device. You can follow the instructions in the app. 


https://skanect.occipital.com/

Select uplink in the iPad 

~~~~~~~~DO NOT USE WITHOUT REWRITING; REFERENCE ONLY - STOLEN FROM JON SCHULL
Position the user in a brightly lit room. Ensure that the user is in a comfortable position, as there should be zero movement of the body being scanned. The 3D scanner works by containing the residual limb in an arbitrary box. As you move around the box, the scanner captures each frame to produce a complete 3D image of the residual limb from all angles. You can then email the .obj files to yourself in the **coloured** view. 

Words of advice: Move the scanner around the residual limb very slowly, as the scanner needs time to capture each frame and match that accurately to the previously captured ones. Try to maintain an equal distance from the model at all angles, so that the model is captured in its entirety from every angle. Do not move the scanner really quickly/ have background movement at any point as this may result in you losing the captured scan if the scanner cannot comprehend the movement. I.e. keep curious pets out of the room. It is also of paramount importance that the subject does not move during scanning, as this will definitely distort the scan. You should first practice on a stationary object to get a good grasp of the techniques. 

Before you begin scanning, clearly and accurately mark out all the relevant anatomy of the patient’s residual limb. This allows you to accurately modify the 3D model later on. 
Refer to this article on [Anatomy of the Elbow for e-NABLErs](https://docs.google.com/document/d/12To0gM6TY2hzxI2KuGfBxE8_ESJ8NGhvxhxpWVezP_M/edit?usp=sharing) for how to position and mark the residual limb. 

With the residual arm held in the correct position, take an accurate horizontal length measurement from the end of the user’s residual arm to the back of his/her elbow joint. (The longest part of the socket) This would allow accurate scaling of the model to the user’s residual arm later on. 





