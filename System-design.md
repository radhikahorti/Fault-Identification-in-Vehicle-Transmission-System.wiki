This chapter’s goal is to provide a detailed description of the process of solving
the given problem statement using a functional block diagram and architecture. Design
alternatives for segregating faulty and healthy data are also discussed.

## 2.1 Functional block diagram
![image](https://github.com/radhikahorti/Fault-Identification-in-Vehicle-Transmission-System/assets/126252781/bef70b50-3703-4123-b32f-6b4d72a5b9a6)
Figure 2.1: Functional block diagram for gear fault diagnosis

The following are the two basic classifications of fault diagnosis methods:
1. Data-driven -> This method evaluates measured data from the system to experimental faulty and
healthy data to detect any deviation from normal performance.
2. Based on a model -> This method compares measured information from the system to information obtained from a mathematical model defined for similar conditions.

We chose a data-driven fault diagnosis method.

The input, which is the gear’s vibration signal, is gathered under various load
circumstances ranging from 0 to 90, as shown in Figure 2.1. The vibration sensors positioned
around the gear’s axes provide this vibration signal. Then, this data is integrated
into a single dataset after being classified as either healthy or flawed. There are a total of
five feature variables in this dataset: four vibration sensor values, and the load and one target variable(failure). Then, a 70:30 split is made between the test and train portions
of this dataset is made. The SVM model is then trained using the train dataset. We
obtain the classification of the data as fault or non-fault at the end, as demonstrated in
the block diagram’s output step. Here the faulty data is represented by 1 and the healthy
data is represented by 0.

## 2.2 Design alternatives
The following are the design alternatives:

1. **Gear fault diagnosis using Support Vector Machine(SVM) and Sparse Auto Encoder(SAE)**->
In this, a labelled train dataset is used to train the SVM model for
performing the gear fault diagnosis. Additionally, if the dataset is complicated,
features are extracted using SAE and then passed through the model to improve
performance.

2. **Gear fault identification Using Random Forest Classifiers**-> In this, a labelled train dataset is used to train the Random Forest Classifier model for performing the gear fault diagnosis. The classification is done using a cluster of decision trees and the tree that gets the most number of votes is selected as the final classification.

3. **Gear fault detection using convolutional neural networks**-> 
In this, a labelled train dataset is used to train the CNN model for
performing the gear fault diagnosis. Windows of data is used for testing the model
so as to reduce the number of train samples. The whole dataset is reduced to 7138
samples, each sample consisting of 100 datapoints and 5 features.

## 2.3 Final design 

The solution chosen is the SVM algorithm for gear fault detection, as the implementation
of the algorithm is easy. Also SVM algorithm provides better accuracy in
higher dimensions and is memory efficient. The model requires both healthy and faulty
data from the gears vibration signal, and this data is then classified into one of the two
classes present (H or F), as explained in Chapter 3.

