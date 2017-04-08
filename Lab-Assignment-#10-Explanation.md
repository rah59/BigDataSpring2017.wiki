1) Tensorflow Programming 

The goal was to retrain the Inception Model final layer for Image Dataset that is not covered in class.
The dataset that I chose was the CIFAR-10 dataset.

The CIFAR-10 dataset consists of 60000 32x32 color images in 10 classes, with 6000 images per class. There are 50000 training images and 10000 test images.

Following are the classes in the dataset. The classes are completely mutually exclusive. There is no overlap between dog and horse.

Airplane Automobile Bird Cat Deer Dog Frog Horse Ship Truck

I chose upto 20 random images from the dog class and the horse class. The inception model was retrained to classify the given image into the dog or the horse class.

Following are the tensorboard captures of the classification.

![Accuracy and Cross Entropy of the model](https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20assignment%20%2310a/Documentation/Screenshot%20from%202017-04-06%2021_48_27.png)

![Activations for training and validation](https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20assignment%20%2310a/Documentation/Screenshot%20from%202017-04-06%2021_49_18.png)

With the model trained with the new images, i tried out the classifier on a dog image. The classifier returned a score of 0.45671 for dog and 0.31677 for horse. While the result is barely correct, the model is not very good. I feel that the reason for the model not being very good is the low number of images that were used to train the model. With a higher number of images, results would have been better.

Code is available at http://github.com/rah59/BigDataSpring2017 under Lab Assignment #10a