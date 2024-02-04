This chapter discusses the techniques used for optimization of the selected solution for
classifying faulty gear data.

Optimization is one of the most important techniques used in machine learning
to get highly accurate results and hence this technique is employed to SVM model.The
most important thing to keep in mind whilst optimizing the code is to ensure that the
functionality of the code does not change, only the performance of the model obtained is
enhanced.

## 4.1 Types of Optimization
The following techniques are used for optimization of the solution:

1. **Select the appropriate algorithm for gear fault identification** ->
Computer complexity theory, which provides a theoretical estimate for the
resources needed by an algorithm to solve a particular computational issue, includes algorithm
analysis as a key component. Determining the amount of time and space resources
needed to execute an algorithm is done through analysis.

2. **Select the appropriate classifier** ->
An algorithm known as a classifier in machine learning automatically arranges
or categorizes data into one or more of a set of "classes”. A receiver operating characteristic
(ROC) curve or another graphical performance indicator, such as accuracy, are frequently
used to assess classifiers. It is important to select the best classifier so as to achieve the
best performance of the model. We have selected the SVM algorithm for training and classification.

3. **Importance of kernel** ->
“Kernel” is used due to a set of mathematical functions used in Support Vector
Machine providing the window to manipulate the data. So, Kernel Function generally
transforms the training set of data so that a non-linear decision surface is able to transform
to a linear equation in a higher number of dimension spaces. The RBF kernel is used in
this project to classify non-linear faulty gear data.

## Selection and justification of optimization method

![image](https://github.com/radhikahorti/Fault-Identification-in-Vehicle-Transmission-System/assets/126252781/b4947046-1689-4a9f-927a-f4fb2ac28dd4)

Figure 4.1: t-SNE of the gear fault diagnosis dataset

For visualizing the dataset,the tool used t-SNE(t distributed Stochastic Neighbours
embedding algorithm ) which preserves local similarities and hence gives a feel as
to how the data is arranged.

As clearly visible in the Figure 4.1, it highly impossible to locate a linear
hyperplane for the given data.Hence non-linear SVM is used for classifictaion of gear
data into fault or non-fault.The use of this algorithm requires a kernel,which basically
maps the data into a higher dimension to help segregate the data.In kernel applied is
RBF.They are widely used kernels due to there similarity to the Gaussian distribution.It
can be mathematically represented as follows with the variance in the denominator and
the distance between the points in the numerator:

F(x1, x2) = e^[(||x1−x2||)^2)/2σ^2] ........[1]

In the above equation,

F(x1,x2)- represents the RBF kernel function

(||x1 − x2||)2-represents the euclidien distance.

σ -represents the variance.

In python, the RBF kernel has two parameters ‘c’ and ‘gamma’.The model
was tested under various conditions for these two parameters and the following results
were obtained:

![image](https://github.com/radhikahorti/Fault-Identification-in-Vehicle-Transmission-System/assets/126252781/1b01c2bc-5e78-4952-976e-3a3205de8ccc)

Figure 4.2: Accuracy vs Kernel parameters for Gear Fault Diagnosis Model

Hence it is observed that as the parameter ‘gamma’ decreases ,the variance of
the data increases and in turn the accuracy of the model is increased.

