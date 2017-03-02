1) Spark Programming

The goal was to use our own dataset for Image Classification/Object Detection Problem and handle fuzzy classification/object detection task using at least two classification algorithms. I chose to stick with Decision Tree and Random Forest.

I wanted a video where we had multiple wild animals and found a video on youtube that had a bear, lion and tiger all in the same video. I downloaded the video and converted it into mkv file and split up the video into 30 second segments. 

Using one of the 30 second segments, ran Object detection. It ran fine but did not detect the presence of the lion, tiger and bear in the video even with the model images being the pictures of the same exact lion, bear and tiger. It failed to create the unified features.txt file. 

Video file used - https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20Assignment%20%236/Documentation/MySample.mkv

Training images used 

![](https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20Assignment%20%236/Documentation/Bear.png)

![](https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20Assignment%20%236/Documentation/Lion.png)

![](https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20Assignment%20%236/Documentation/Tiger.png)

Then I chose to run feature extraction for each of the images seperately to create the features files for each of the animals. Using these feature files, I tested with random images of lion, tiger and bear downloaded from google.

Testing images used

![](https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20Assignment%20%236/Documentation/bengal-tiger.jpg)

![](https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20Assignment%20%236/Documentation/female_lion.jpg)

![](https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20Assignment%20%236/Documentation/grizzly-bear.jpg)

Following is the accuracy and confusion matrix obtained on the test data.

Grizzly Bear - RF

0.0 : (0,100.0);
(1,0.0);
(2,0.0)
(0.0,0.0)
Accuracy:1.0
Confusion Matrix:
1.0  

female_lion  - RF
0.0 : (0,100.0);
(1,0.0);
(2,0.0)
(0.0,0.0)
Accuracy:1.0
Confusion Matrix:
1.0 

bengal-tiger - RF
0.0 : (0,100.0);
(1,0.0);
(2,0.0)
(0.0,0.0)
Accuracy:1.0
Confusion Matrix:
1.0  

bengal-tiger-DT
0.0 : (0,100.0);
(1,0.0);
(2,0.0)
(0.0,0.0)
Accuracy:1.0
Confusion Matrix:
1.0  

female-lion-DT
0.0 : (0,100.0);
(1,0.0);
(2,0.0)
(0.0,0.0)
Accuracy:1.0

grizzly-bear - DT
0.0 : (0,100.0);
(1,0.0);
(2,0.0)
(0.0,0.0)
Accuracy:1.0
Confusion Matrix:
1.0

2) Android App using Clarifai API

I chose to use the "Mouth Sore" model that I had already created in Clarifai for the Project. The exercise ws to create the android app and pass a test image (sore.png) to Clarifai from the App. It took a lot of effort as I am running Android studio in Parallels on a MacBook PRo. Android emulator does not work in a parallels environment. In order to make this work, I had to install Visual studio emulator for android and then wrestle with Android studio to sense it. After all the work, here are the screenshots of the app as it exists now.

![](https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20Assignment%20%236/Documentation/Screen%20Shot%202017-03-02%20at%2010.35.49%20AM.png)

![](https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20Assignment%20%236/Documentation/Screen%20Shot%202017-03-02%20at%2010.39.24%20AM.png)


Code is available at http://github.com/rah59/BigDataSpring2017 under Lab Assignment #6