1) Spark Programming

For this exercise, I am using a dataset referred to as the senthil face database that comes from http://www.geocities.ws/senthilirtt/Senthil%20Face%20Database%20Version1

This is a supposed extension of the face recognition requirement that the national lab needed from before. The goal is to match up the face image in the test data with the right person based on the training model.

The senthil face database contains 80 color face images of 5 people (all are men), including frontal views of faces with different facial expressions, occlusions and brightness conditions. Each person has 16 different images. The face portion of the image is manually cropped to 140 x 188 pixels and then it is normalized. (Source:http://www.geocities.ws/senthilirtt/Senthil%20Face%20Database%20Version1)

We will extract Key Descriptors from the Training set, which includes 13 facial images of 5 people, totaling 65 images. With the Key descriptors we will form a 'K' cluster of 100. Then we train a random forest model to classify the images into 5 classes.

Code is available at http://github.com/rah59/BigDataSpring2017 under Lab Assignment #4