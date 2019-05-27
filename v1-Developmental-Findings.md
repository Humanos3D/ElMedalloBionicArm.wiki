# Introduction

This chapter is intended for members of the wider eNABLE community and other groups interested in creating and developing low-cost prosthetics for people around the world. It will cover the findings from several months of robotic prosthetic development and will cover things such as sensor selection, design constraints and parts selection. 

This document lays out the findings of a small team working part time for ~4 month to develop a very lost cost robotic prosthetic.  We are primarily optimising for cost and so our design choices will reflect that while a lot of other robotic prosthetics available have a **much** higher cost compared to a ArmPO3 (for example).

This document is not designed for people interested in pursuing the design we have created but for people wishing to pursue their own low-cost robotic arm designs. This document should give you a big head start in component selection and speed up your initial research and experimentation process. 

### Potentially Interested Parties
Please see [this issue](https://github.com/enable-medellin/robotic-arm/issues/34)

### Sensor Selection
For a few months in early 2019 eNABLE did an investigation of low cost EMG sensors. This work was done by Brynmor Davis and the results of his research can be found [here](Sensor-Documents). The articles on the [OYMotion](The-OYMotion-EMG-Sensor) sensor (that eventually ended up in the EL Medallo) and the [EMG algorithm](initial-EMG-Algorithm) are recommended reading if you are interested in this aspect of the design. 

### Battery Selection and Battery Life
We selected lithium ion batteries for their ubiquity, low cost and ability to handle many charge and discharge cycles. 
We experimented with lithium polymer batteries but we found that the maximum safe discharge rate was below what the 2 servo motors could draw if they were stalling. During testing the internal current limiters in the batteries were triggering during every test we did and so we had to leave them in favor of the 18650 lithium ion cells. 

##### Battery Life Calculations:
- Battery energy capacity: 2 * 3000 mAh * 3.7 V = 80 kJ
- Worst-case motor power usage: 2 * 6 V * 1.4 A (stall current, will be less than this) = 16.8 Watts
- Voltage regulator efficiency ~90%.

This equates to a 70 minute estimated motor run time under peak power usage (both motors constantly under stall current). It is expected that this will be sufficient for 12 hours of standard usage throughout the day, but further testing on this is needed.

### Motor Selection
There is the potential for a lot more optimisation in this area of the prosthetic. Potentially [low profile](https://www.ebay.com.au/itm/HRC31077S-Hitec-HS-77-Low-Profile-Ball-Bearing-Servo/401169920191?epid=691188524&hash=item5d679730bf:g:92EAAOSwvzRX1OSr) servo motors such as the HS-77BB might be useful, even though their torque is only ~1/3rd as much as the MG-996 servos used in the El Medallo. 

### Design Findings and Problems
- Weight Distribution
- Fitting in all the components. 