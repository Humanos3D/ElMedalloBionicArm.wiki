<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Upper%20Arm%20Assembly%20Rendering.jpg" width="700" align="middle">

# Disclaimer
The instructions presented below are for a form fitting insert, **not a prosthetic socket**. A prosthetic socket is designed to selectively apply pressure to the patient’s elbow joint to provide firm support. Our design instead integrates the bionic to the residual limb using a custom fit insert with straps wrapping around the lower humerus and tricep brachii region. Patient feedback on comfort and areas of sensitivity was utilized to fine tune the final product. While this approach has proven to be functional thus far, it is _not_ considered to be a prosthetic socket. 

If you wish to create a proper socket that correctly interfaces with residual limb anatomies unfortunately there are no guides we feel we can recommend that are comprehensive enough. However, if you decide to undertake this task the workflow outlined below can easily be applied to produce a functional bionic-limb interface. We strongly recommend you consult professionals with specialist knowledge in prosthetic design.

If you have any suggested guides/resources appropriate for this application or have experience in prosthesics and want to help, please contact us at enablemedellin@gmail.com


# Introduction
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/real%20xploded%20view.jpg" height="300"> 


The design we've devised here is a bionic to residual limb interface that integrates directly into the upper forearm and satisfies our goal of full modularity of all internal components. The workflow illustrated below walks through the process of preparing patient scans, creating "castings" of the arm model, and integrating socket designs for the Kwawu Arm 2.0. As stated earlier, for those interested in utilizing other arm designs or classical sockets, this workflow is easily translatable (notes for these modifications are also included below).


<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/rendered%20final%20product.png" height="300">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/exploded%20view.png" height="300">


# Prerequisites
This tutorial is geared towards individuals with some experience with common CAD modeling tools such as Autodesk Inventor or SolidWorks. Experience in manipulating meshes is also highly recommended to reduce deign and print issues down the line. 

Prior to beginning your design process for a patient in need of custom socket interface, we highly recommend taking the Autodesk Product Design Course in Prosthetic Design (you can find it [here](https://academy.autodesk.com/course/119049/product-design-prosthetic-design)). While the course focuses on leg prostheses, the content is highly adaptable to our purposes and provides a strong foundation in utilizing Fusion360's suite of modeling environments.

The full process outlined here took 20 hours (start to finish) to complete for our patient, including course completion, learning mesh modification procedures, and socket integration. However, now we're been able to replicate the workflow under 2 hours consistently.

## Required Software
* Meshmixer - for agile modification/simplification of 3D scans
* Meshlab (optional) - for detailed mesh repair/analysis
* Fusion360 - for socket casting and upper arm integration
* Slicing Software of choice - for 3D printing in desired quality

## Recommended Tools
* Powerful Workstation - ensure minimum system requirements for 3D modelling/rendering tasks
* Drawing Tablet (optional) - useful for ideation process (sketches and brainstorming)


# Refining the 3D Scan - Meshmixer/Meshlab
3D scans are a versatile tool for capturing digital models of patients' residual limbs. However, often times scans require some processing and repair before beginning the socket design process. Meshmixer is our software of choice for these tasks. More comprehensive mesh analysis may be performed on Meshlab (only necessary is scan quality is extremely poor).


1.	Acquire patient scan in OBJ file format. Import to **Meshmixer** and use the view cube to inspect the mesh.
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/arm%20scan.jpg" height="300">

_raw scan capturing full scene_


2.	The scan usually captures extraneous details such as other people and objects. Use **Lasso** tool under the **Select** tab to gradually remove components until only the patient’s residual limb remains.
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/removed%20excess%20details.png" height="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/removing%20extra%20details%20from%20scan.png" height="200">

_isolating the residual limb portion_


3.	At this point, some scrap meshes will likely remain. To remove these features, use the **Separate Shells** tool under the **Edit** tab to view the separate scrap meshes. Select unwanted scrap meshes from the Object Browser and delete them from the model.
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/removing%20scrap%20meshes.png" height="300">

_removing shrapnel from model_


4.	Finally, auto-repair the residual limb model using the **Inspector** tool under the **Analysis** tab. This will usually eliminate all critical mesh errors that can lead to design and print challenges down the road.
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/fully%20editted%20scan.png" height="300">

_refined scan mesh ready for use_


5.	With the refined scan model, use the **File – Export** function to export the model as an OBJ.


# Creating the Socket Body - Autodesk Fusion360
With a clean model of the patient's residual limb, we can proceed to creating the socket body. Fusion360 allows us to effectively create a casting of the patient's limb and modify regions of the socket body based on support and comfort considerations. We would like to again reiterate that are design is not considered a true prosthetic socket, but the same workflow can be utilized to produce sockets provided you have specialist knowledge.


1.	Open **Fusion 360** and in the left panel, create a **New Project** for your socket design process. Within the project, you can upload the modified scan OBJ as well as any other models you would like to use later in the design process. 
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/upload%20scan%20to%20fusion.png" height="500">

2.	Open the arm scan file to begin work on the socket. Use the **View Cube** and **Orbit** tools to inspect the modified scan and workspace.
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/scaned%20object%20in%20fusion%20environment.png" height="500">

3.	Switch from the **Model** environment to the **Sculpt** environment. Make a plane normal to the tip of the residual limb. Then create a cylinder that fits over the stump like a sleeve. Increase the height and diameter faces to 8 and 10 respectively. Once the cylinder is position around the portion of limb where the socket will be prepared, hit OK and finish the form. Using the **Modify** tools, extend the edges of the cylinder and seal off the stump end with the **Fill Hole** function. Then use the **Pull** function under the **Modify** tab and pull the cylinder to the residual limb. Be sure to select all vertices. 
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/created%20plane%20for%20cylinder.png" height="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/create%20cylinder.png" height="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/edit%20cylinder.png" height="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/sealing%20cylinder%201.png" height="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/sealing%20cylinder%202.png" width="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/sealing%20sylinder%203.png" width="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/pull%20function%201.png" width="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/pull%20function%202.png" width="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/pull%20complete.png" width="200">
 
4.	Now, the spline body is looking a bit more like a socket. However, there are regions where the spline is inside the residual limb. We need to use the **Modify** tool in the **Sculpt** environment to lift faces out of the limb. The goal is the modify the spline until no limb (pink) is visible. We also want this spline to be as close to (but not touching) the limb. 
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/modify%201.png" width="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/modify%202.png" width="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/modify%20final.png" width="200">

5.	Now, we have a spline body that is effectively a skin (exterior profile) of the residual limb. It also effectively serves as the internal profile of the socket body. Name this spline body as “Limb Topography”. Copy the spline and name the copy “Socket Body”. Use the **Scale **function under the Modify tab in the **Model** environment to scale the Socket Body spline by 5%. Then return to the **Sculpt** environment and use the **Thicken** function under the **Modify** tab to thicken the spline by 2.5 mm outwards. The Socket Body spline is complete.
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/scale%20up%20skin.png" height="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/thicken%20spline.png" height="200">
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/thickened%20spline.png" height="200">

6. Now to convert the **T-Spline** model of the socket into a **Fusion Body**, use the **Convert** function under the **Modify** tab and specify **T-spline to BRep** as the type of conversion. Now, the model is ready to be integrated into the upper arm components of the bionic.

NOTE: For those interested in designing a proper prosthetic socket interface, you can complete steps 1-4 and then use the **Modify** functions to create modifications on where pressure or decompression ought to be applied. Once satisfied, you can scale and thicken the model so that the printed socket will comfortably fit the patient. For our purposes printing in TPU, scaling the model by 5% was perfect. The scale factor is subject to change based on the material, type of extruder, and print bed your printer possesses.


# Upper Forearm Socket Integration - Autodesk Fusion360
This section will be an outline on how to modify files generated form OpenSCAD to integrate the patient's socket directly into the bionic. In order to do this, you need files for the sized Arm2 and its interior profile. Instructions to generate these files can be found in an earlier chapter of this wiki.

1. Open the Arm2, Arm2 Interior, and Socket Body in a new Fusion project. Position the socket inside the Arm2 Interior for optimum support and security for the patient. Then use the **Combine-Join** function under the **Modify** tab in order to fuse together the internal profile and the socket body.
2. Now, you need to make modifications to the fused socket body and the Arm2 File to make create openings for the EMG sensor and a mechanism to fasten the two parts together. The EMG positioning in the patient's forearm will depend on each case and therefore, the Arm2 design must be custom-altered for each unique patient. For our purposes, we designed the Upper Arm region to screw together and fasten with bolts housed inside the fused socket body.