This chapter discusses the solution chosen, gear fault identification using SVM,
and defines the algorithm used in the project. The project flowchart is also included in this
chapter. A brief overview of the architecture and structure of the SVM is also provided.

## 3.1 Specifications and final system architecture

### 3.1.1 Support Vector Machine(SVM)

Support Vector Machine(SVM) is a machine learning commonly used in classification.
It is basically used to classify cases by finding a separator.This separator is termed
as the hyperplane. The SVM algortihm can be classified based on the number of classes
present in the dataset after classification.If there are more than 2 classes present then
it known as a Multi-class SVM algorithm.In our case, only 2 classes that is healthy and
faulty are present, hence the task of classification becomes simple and also the process is
memory efficient. Based on the separability of data, SVM can be classified into two types:
Linear SVM and Non-Linear SVM.The understanding of this concept is simple,if the data
is linearly separable we use Linear SVM else we use Non-Linear SVM. For classifying
non-linear data, the SVM algorithm makes use of kernels.The kernel can be viewed as a
mapping function, that is it converts the data present into a higher dimension so as to
find a hyperplane for classification.The different types of kernels present are radial basis
function(RBF), sigmoid and polynomial. The accuracy of the SVM model is determined
by the distance of the support vectors to the hyperplane.This distance is also known as
’margin’. As we have applied non-linear SVM,complex calculations are involved and the
data is classified based on labels.In this project,a labelled dataset for fault gear data of
the AT system is passed to train the SVM model. As the data is highly non-linear, RBF
kernel is used to help with the classification. This trained model is then used to predict
the test data results, and the subsequent accuracy is calculated.

![image](https://github.com/radhikahorti/Fault-Identification-in-Vehicle-Transmission-System/assets/126252781/b3815595-93d9-4da9-8df0-f5fafdcb2231)

Figure 3.1: Two dimensional SVM

### 3.1.2 Raspberry Pi 3 specifications:

The Raspberry Pi 3 is used to implement the SVM model.The board requires an OS to
work called the Raspberry Pi OS installed on a micro SD card and also a power supply
of 2.1A is required by the board to run.Raspberry Pi OS has a desktop environment,
PIXEL, based on LXDE,which looks similar to many common desktops, such as macOS
and Microsoft Windows. The desktop has a background image. A menu bar is positioned
at the top and contains an application menu and shortcuts to a web browser (Chromium),
file manager, and terminal. Jupyter Notebook is then installed and then the model is
dumped onto the board.The board has the following specifications:

* Quad Core 1.2GHz Broadcom BCM2837 64bit CPU
* 4GB RAM.
* BCM43438 wireless LAN and Bluetooth Low Energy (BLE) on board.
* Micro SD port for loading your operating system and storing data.
* CSI camera port for connecting a Raspberry Pi camera and DSI port for touchscreen
display.
* Full size HDMI.

![image](https://github.com/radhikahorti/Fault-Identification-in-Vehicle-Transmission-System/assets/126252781/4e7fa076-9b07-4e8c-8d79-90370fc6379e)

Figure 3.2: Raspberry Pi 3

### 3.1.3 Dataset Construction:
![image](https://github.com/radhikahorti/Fault-Identification-in-Vehicle-Transmission-System/assets/126252781/8984e63f-6d63-4f42-8508-cb526292e1ff)

Figure 3.3: Final Dataset for Gear Fault Diagnosis

The dataset[1] includes the vibration sensor readings by SpectraQuest’s gearbox
fault diagnosis simulator. In this dataset, there are 4 vibration sensors placed along
the axis of the gear and the readings are recorded for various load conditions from 0 to
90.In the Figure 3.2,the columns a1, a2, a3, a4 represent these values (W/m2).The whole
dataset is divided into two parts:
1. Healthy
2. Broken
Each part contains 10 files for different loads.

First, the load condition and failure condition for each file is specified and then
all the samples are connected into a single dataset. Hence the final dataset has 5 feature
variables, that is the four vibration sensor readings and load, and one target variable
failure. A preview of the dataset is shown in Figure 3.2.

## 3.2 Algorithm
The algorithm of the soultion for classifying faulty gear data has the following steps:
* Step1:Obtain gearbox vibration signals for various load conditions
* Step2:Define the healthy and faulty data by labelling them and merge.
* Step3:Separate the dataset into train and test samples.
* Step4:Define the model based on the train dataset.
* Step5:Check for the accuracy of the model obtained with the confusion matrix.
* Step6:Classification using trained model.
* Step7:Check for the accuracy of the model obtained with the confusion matrix.
* Step8:Implementing on Raspberry Pi-3.

## 3.3 Flowchart for Gear Fault Diagnosis.
The flowchart of the solution for gear falt diagnosis can be represented as
follows in Figure 3.3.

First we obtain the readings of the four vibration sensors along with the
load for the gear.In the dataset these are represented as a1, a2, a3, a4 and load. Then
these datapoints are annotated as healthy or broken and then merged to form a single
datset.This final dataset is then split in the ratio 70:30 to form the train and test data.The
parameters for the RBF kernel are then set and the SVM model is trained.This trained
model is then used to classify the test data as healthy or broken.The predicted results are
compared to the actual results and the accuracy of the model is calculated.

![image](https://github.com/radhikahorti/Fault-Identification-in-Vehicle-Transmission-System/assets/126252781/c57f8b57-275c-4728-8324-4f44d0548ef2)

Figure 3.4: Flowchart for Gear Fault Diagnosis
