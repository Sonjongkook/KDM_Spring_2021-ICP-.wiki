Download the source code and make sure it is running at your end.Perform the following:

1)Use the source code for CNN and run it on a different data set and report the following:

# a)accuracy of the model

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP11/Documentation/4.PNG)

## Accuary of auto encoder
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP11/Documentation/6.PNG)

## Accuary of CNN
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP11/Documentation/accuracy%20for%20autoencodere.PNG)

# b)Describe the Data set

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP11/Documentation/1.PNG)

For this ICP-11 I used the CIFAR-10 dataset. It consists of 60000 32x32 color images in 10 classes, with 6000 images per class. The dataset consists of 60,000 32 x 32 color images in 10 classes, with 6,000 images per class. There are 50,000 training images and 10,000 test images. These images are taken in varying lighting conditions and at different angles, and since these are colored images, and we will see that there are many variations in the color itself of similar objects.


# c)Hyper parameters that you have used 

I have added a layer for encoder and decoder which has 1024 units

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP11/Documentation/2.PNG)

* filter_size - It refers to the dimensions of the filter/kernel in the ConvNet (3x3 is the currently most widely used filter size. This is because 3x3 is usually the smallest filter size to do image processing).

* pool_size - The size of the smaller matrix that will be overlaid upon the feature map. In this example, we will use a value of 3, which indicates that our pooling matrix will be a 3x3 matrix.

Also, modified CNN model's filter_size to 6 and pool_size to 3 for better results.

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP11/Documentation/3.PNG)

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP11/Documentation/HyperParameter.PNG)

# d)Any other observation that you have made

Overall, the accuracy of the cnn model is relatively low compared to autoencoders in spite of changing the hyper parameters for the model. Autoencoders is an elaborate process on images, so details of images are not lost. 