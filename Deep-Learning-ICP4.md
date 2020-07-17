**Deep Learning ICP4**

**Name: Lavanya Gadde**

**Class ID: 12**

**Video Link:** https://youtu.be/rHIZmk71kcI

1. Followed the instruction below:

   •Convolutional input layer, 32 feature maps with a size of 3×3, and a rectifier activation function.
  
   •Dropout layer at 20%.

   •Convolutional layer, 32 feature maps with a size of 3×3, and a rectifier activation function.
   
   •Max Pool layer with size 2×2.

   •Convolutional layer, 64 feature maps with a size of 3×3, and a rectifier activation function.

   •Dropout layer at 20%.

   •Convolutional layer, 64 feature maps with a size of 3×3, and a rectifier activation function.
   
   •Max Pool layer with size 2×2.

   •Convolutional layer, 128 feature maps with a size of 3×3, and a rectifier activation function.

   •Dropout layer at 20%.
   
   •Convolutional layer,128 feature maps with a size of 3×3, and a rectifier activation function.

   •Max Pool layer with size 2×2.

   •Flatten layer.

   •Dropout layer at 20%.

   •Fully connected layer with 1024 units and a rectifier activation function.

   •Dropout layer at 20%.

   •Fully connected layer with 512 units and a rectifier activation function.

   •Dropout layer at 20%.

   •Fully connected output layer with 10 units and a Softmax activation function

Source Code: 

Output:

Observations: It is observed that performance decreased after applying given changes.

2.predicted the first 4 images of the test data. Then, printed the actual label for those 4 images and observed the model predicted correctly.

Source Code:

Output:

3. Visualized Loss and Accuracy using the history object.

Source Code:

Output:

Bonus Question:
Program question 2 using the saved model (.h5 model)

Source Code:


Output:


