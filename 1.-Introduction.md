## 1.1 Motivation
Vehicles were mostly mechanical systems with little to no involvement of electrical systems
at the start of the automotive industry. The system’s safety criteria were also not
very stringent.However, as the industry’s competition increased, so did the demand for
performance and functionality. Technological advancements added complexities to the
system.As a result, electrical systems were added to vehicles to perform critical functions.
Because not all flaws can be avoided during the design stage, only the likelihood of their
occurrence can be reduced. It is still essential to spot the occurrence of these malfunctions
anytime they occur all through the system operation.

The first step in ensuring the system’s functional stability is fault diagnosis.
Simply put, it is the identification and isolation of potential faults in the AT system or
any system in general.

An automatic transmission (AT) system is a multi-speed gearbox attached to
a vehicle’s internal combustion engine that does not necessitate any manual intervention
to change gears. It is also known as a transaxle because it incorporates the transmission,
axle, and differential into a single assembly.In the current scenario, AT systems integrate
up to 6 or more speeds and thus up to 6+1 gears (6 speed ratio gears and 1 reverse), so
gear faults such as broken teeth in the gears are highly likely, making it critical to identify
these gear faults present in the system.

## 1.2 Objective
The following objectives were established to ensure the project’s successful conclusion:
* To understand the need for fault diagnosis of the automatic transmission system
* To implement a SVM model for the gear fault diagnosis of the automatic transmission
system.
* Simulation and Visualization of the model.
* Implementation of the model on Raspberry Pi3.

## 1.3 Literature survey
In order to comprehend the scope and application of the gear failure diagnosis,
the following papers were referred:

### 1.3.1 Fault identification of vehicle automatic transmission based
on sparse autoencoder and support vector machine

This paper focuses on fault identification and classification based on SVM algorithm.
The authors have found that even though the SVM algorithm has got good
accuracy whilst classifying the faults it provides an uneven performance once the parameters
of the kernel is changed. As the dataset was quite complex in nature, extracting the
features of the dataset and passing the feature vector to SVM would provide better performance.
The feature extraction was done using sparse autoencoder(SAE). The authors
found that with feature extraction, the performance of the SVM algorithm is increased. 

### 1.3.2 Low power on-chip implementation of enhanced SVM algorithm
for sensor fusion based activity classification in
lightweight edge devices

This paper proposes an enhanced SVM algorithm for smart home activity data
classification with improved performance and low battery and memory usage.To verify the
performance of the model proposed the authors have used MNIST dataset. The models
performance was evaluated on ’Raspberry Pi3’ and ‘STM32 Discovery board’.It was found
that Raspberry Pi3 had a better performance between the two.

### 1.3.3 An Approach to Fault Diagnosis for Gearbox Based on
Image Processing

On the basis of image processing technology, an unique fault diagnosis approach
for gearboxes is suggested was proposed by the authors.The three main steps of
the approach are as follows. (1) The image production procedure begins with the application
of a bispectrum analysis to convert the vibration following wavelet denoising and
Hilbert demodulation. (2) The method of feature extraction is the next phase. SURF is
used to automatically extract the feature points from the bispectrum contour map. (3)
The third phase is the fault pattern recognition method, whereby the gearbox problem
categories are identified using ELM based on the features retrieved by SURF.

### 1.3.4 Model-Based Fault Diagnosis of Automatic Transmissions

This paper provides a generalized method for constructing an automatic transmission’s
structural model solely from a stick diagram and a clutch engagement table.It
employs kinematic modelling for automatic transmissions, which is a bit conservative
but has the advantage of resilience because these kinematic connections hold true under
steady-state and transient settings alike.

## Problem statement

On-board implementation of the SVM algorithm for fault identification of vehicle automatic
transmission system.




