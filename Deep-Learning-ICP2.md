**Deep Learning ICP2**

**Name:** Lavanya Gadde

**Class ID:** 12

**Video Link:** https://youtu.be/HI6O74hygZ0

1. using the history object in the source code, plotted the loss and accuracy for both training data and validation data using matplotlib library.

Source code:

![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img1.png)
![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img2.png)

Output:

![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img3.png)
![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img4.png)
![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img.png)

2.plotted one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image in the test data.

Source Code:

![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img6.png)
![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img7.png)

Output:

![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img8.png)
![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img9.png)

3. We had used 2 hidden layers and Relu activation. Added two more hidden layers and the activation is changed from relu sigmoid.

Source Code:

![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img10.png)
![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img11.png)

Output:

![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img12.png)
![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img13.png)
![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img14.png)

Observations: Upon adding 2 additional layers and activation changed to Sigmoid, it is observed that model loss increased and accuracy decreased for both train and validation data

4. Run the same code without scaling the images. and plotted loss and accuracy for train and validation data.

Source Code:

![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img15.png)
![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img16.png)

Output:

![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img17.png)
![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img18.png)
![](https://github.com/lavanyagadde/python/blob/master/Deep%20Learning/ICP2/Document/img19.png)

Observations: Without Scaling for the above code, it is observed that model loss increased and model accuracy decreased for both train and test data.