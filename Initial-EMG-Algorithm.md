## Introduction

The EMG sensor provides an analog voltage that we need to convert into a suitable binary triggering signal for the hand.  The simplest approach would be a threshold, but we have observed noise, offsets and varying signal levels in the analog EMG voltage.  Something a little more sophisticated is needed, but it should be very low computational cost.

## Requirements

The algorithm needs to be 
* Computationally inexpensive - ideally we can run multiple channels simultaneously on an arduino (or other low power microprocessor)
* Is robust to noise
* Is robust to a slowly-varying offset in the signal.  For ideal sensor placement we should see 0V for no signal, but I have observed cases where we get a bias voltage.
* Handles varying signal levels and other patient-to-patient differences.
* Respects the kind of signal we need for the hand (e.g., no fast switching between 0 and 1).
* Minimizes false positives and false negatives.

Sensor choice

Rate calculation

Debug signals and plotter

Filtering

Required times for rise and fall



Current algorithm is nonlinear (switching behavior) which can result in unforeseen problems.  Will want to keep an eye on it.