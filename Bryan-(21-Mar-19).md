## FlexVolt Testing

We saved 5 datasets from the FlexVolt. The first three are 1 channel, the fourth is 2 channel, and the fifth is 3 channel. In order we collected data from: 

1. the bicep;
1. the tricep (refer to second image below);
1. the upper inside stump (see first image below);
1. 2 stump locations (the upper inside and the outside);
1. 3 stump locations (see photo below; the channels should be ordered 1, 2, 3 in the order we attached the electrodes).

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Bryan-1-flexvolt-placement.jpg" width="600">

<img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Bryan-1-flexvolt-placement-2.jpg" width="600">

From memory (it can be confirmed by examining the saved data): we were able to see decent signal in all locations; however, the stump locations were highly correlated, which is a problem if we want to be able to do two grips using only the stump.  In the final dataset we were, I think, able to see some differences between the channels but it will likely take some algorithm refinements to distinguish these and/or training of Bryan.

## Protesis Avanzadas Sensor

I played with the gain a little bit but was unable to get a usable signal from Bryan, despite it working OK on me.  This was a little puzzling.  We should probably try this sensor again, but we certainly observed a person-to-person (Bryn-to-Bryan) difference in sensor performance.  We didn't save any data from the Protesis Avanzadas Sensor.

## OYMotion Sensor

We used CoolTerm to record data from the OYMotion sensor. The resulting files are simply space-delimited text files, recording the output from the Arduino sketch, and they can be easily read by programs such as Excel, Matlab or the numpy Python package.  We have 5 files which, in order, are from these positions:

1. lower inside of stump 
 <img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Bryan-1-oymotion-placement-1.jpg" width="600">

2. lower outside of stump 
 <img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Bryan-1-oymotion-placement-2.jpg" width="600">

3. top of stump 
 <img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Bryan-1-oymotion-placement-3.jpg" width="600">

4. bicep 
 <img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Bryan-1-oymotion-placement-4.jpg" width="600">

5. tricep 
 <img src="https://github.com/enable-medellin/robotic-arm/blob/master/wiki_images/Bryan-1-oymotion-placement-5.jpg" width="600">

From memory (this can be verified by re-examining the data): it took some fiddling to get the tricep working (look for signal later in the data); the top of the stump was pretty marginal; but we generally got something useful in everything perhaps apart from the top of the stump.

## Hand Demo

Bryan was able to close the hand using muscles in his stump.