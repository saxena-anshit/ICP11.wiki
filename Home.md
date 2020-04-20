# ICP 11
## Objectives

Use the source code for CNN and run it on a different data set and report the following:

a) accuracy of the model

b) Describe the Data set

c) Hyper parameters that you have used 

d) Any other observation that you have made

## Results

### a) Accuracy of the model

![](https://github.com/saxena-anshit/ICP11/blob/master/icp11/7.JPG)

### b) Data Set
The data set I used is from Keras Datasets, namely fashion_mnist dataset.
![](https://github.com/saxena-anshit/ICP11/blob/master/icp11/2.JPG)
Has 10 classes as described below:
![](https://github.com/saxena-anshit/ICP11/blob/master/icp11/3.JPG)

### c) Hyperparameters used
I used more filters because the data set of images were more complex than the basic mnist dataset which just had numbers written.
![](https://github.com/saxena-anshit/ICP11/blob/master/icp11/4.JPG)
The metric I used is 'accuracy'.
![](https://github.com/saxena-anshit/ICP11/blob/master/icp11/6.JPG)
I ran it for 50 epochs to get better accuracy.
![](https://github.com/saxena-anshit/ICP11/blob/master/icp11/5.JPG)

### d) Observations

On changing the train/test data split ratio we get the following results:
![](https://github.com/saxena-anshit/ICP11/blob/master/icp11/1.JPG)

This can be because of the small size of the dataset, not enough testing data (as when we increase the testing data accuracy increases), we are just running it for 3 epochs and we did not did not carry out any pre processing of the images like segmentation or data augmentation etc. 


## References
https://keras.io/datasets/
