In this chapter, we discuss the results and compare the results to the desired output.

## 5.1 Result Analysis

The final result which we got after training the model is the successful classification the
gear vibration into healthy and non-healthy, hence helping us identify the broken tooth
present in the gears of the planetary gear set. The same model was dumped onto the
Raspberry PI 3 board and the results were obtained. During the comparison of faulty gear
data, it was found that the model was 64.3% accurate in identification of true faults. That
is in these cases, the SVM model was able to detect broken tooth present in the gears.

![image](https://github.com/radhikahorti/Fault-Identification-in-Vehicle-Transmission-System/assets/126252781/cf680235-764a-42a8-bce2-5b5d703fe1ee)

Figure 5.1: Final classification of test data (blue-healthy, green-faulty)

![image](https://github.com/radhikahorti/Fault-Identification-in-Vehicle-Transmission-System/assets/126252781/afa86273-c341-4f1e-ac68-cfc59dab5017)

Figure 5.2: Confusion matrix of test data

Out of the 12000 test samples, 3065 true samples were classified as healthy, 2569 true
samples were classified as faulty, 4574 false samples were classified as faulty and 1792
samples were classified as healthy. This is illustrated in Figure 5.2.

![image](https://github.com/radhikahorti/Fault-Identification-in-Vehicle-Transmission-System/assets/126252781/6348c2e2-50a1-4a71-914d-c465d01f2391)

Figure 5.3: Hardware setup of Raspberry Pi3

The Raspberry Pi 3 was connected to the system, and the model was dumped onto
the board. The model took 5 minutes and 21 seconds for the execution to take place and
the accuracy was found to be 61%.This is illustrated in Figure 5.3 and 5.4.

![image](https://github.com/radhikahorti/Fault-Identification-in-Vehicle-Transmission-System/assets/126252781/bbf7c8bb-b150-4ff5-a73b-03b37c6d305a)

Figure 5.4: Implementation on Raspberry Pi3

## Discussions
In this section, the design alternatives and the proposed solution are compared:

Random Forest Classifier: It is a supervised learning algorithm used in both
classification and regression. The basic principle of this algorithm is that it combines
multiple classifiers to solve a complex dataset and improve the performance of the model. In
this, the gear fault data is passed through a set of decision trees and the trees that gets
the most number of votes is defined as the final solution. The heat map of the model is
shown in the Figure 5.5 below:

![image](https://github.com/radhikahorti/Fault-Identification-in-Vehicle-Transmission-System/assets/126252781/65766d3e-00c5-45b9-9391-caa493cf7f38)

Figure 5.5: Heat Map of Random Forest Classifier

A heatmap is a two-dimensional graphical representation of data where the
individual values that are contained in a matrix are represented as colors. The Seaborn
package allows the creation of annotated heatmaps which can be tweaked using Matplotlib
tools as per the creator’s requirement. It is clearly observed from Figure 5.5, that the
accuracy of the model on test data (65%) is very low when compared with the training
accuracy . This is observed due to the high similarity between the healthy data and faulty
when the whole dataset is considered. Thus a way to combat this low accuracy is to pass
batches of data into the model so as to reduce the similarity.

Convolutional Neural Network: In this method windows or batches of data is
used to train the model. Each window size is 100 and the stride is 200.Thus the whole
dataset is divided into 7138 windows each consisting of 100 rows and 5 features. The
batch size chosen is 128 and a total of five epochs are run. The heat map of the model is
shown in the Figure 5.6 below:

![image](https://github.com/radhikahorti/Fault-Identification-in-Vehicle-Transmission-System/assets/126252781/a40700a7-c68d-4c9c-a282-f400b4bd2be2)

Figure 5.6: Heat Map of CNN

It is clearly observed from Figure 5.6, that the accuracy of the model on test
data is high when compared with the other two models. This is due to reduction in size of
the training samples of the dataset to the model.
