1) Spark Programming

**Linear Model**

The question asked to build a linear regression model for the chimp dataset. I chose to run a correlation between the age of chimpanzees and the # of times they were feeding. The dataset has the chimps age and the number of times it was feeding and the number of times it was grooming. The chimps age range from 5 years to 22 years. The goal of the linear regression model is to see if there is a correlation between the age of the chimp and their activity. 

Input for this program is the feeding_grooming.data file which looks like below. The first column is the age and the second column is #feeding [space] #grooming

5,20 2
10,12 12
8,14 10
20,8 20
22,6 22
12,10 14

The linear regression model is trained with 95% training data and 5% test data. Output is written to data/LinearRegressionWithSGDModel

**K-means Clustering**

The same chimpanzee dataset was used to see whether we can use K-means clustering to cluster the chimps into two clusters based on their feeding patterns. The input to this program is the feeding_data.txt file which is below.

5.20 5.20 5.20
10.12 10.12 10.12
8.14 8.14 8.14
20.8 20.8 20.8
22.6 22.6 22.6
12.10 12.10 12.10

The output is below.

Clustering on training data: 
([5.2,5.2,5.2],0)
([10.12,10.12,10.12],0)
([8.14,8.14,8.14],0)
([20.8,20.8,20.8],1)
([22.6,22.6,22.6],1)
([12.1,12.1,12.1],0)

It is easy to see from these clusters that the younger age chimps in the age range 5-19 are clubbed into Cluster 0 while the ones in the range 20-22 are in Cluster 1.

**Video Annotation**

The idea is to grab the keyframes from the video and then pass it to clarifai to get the annotations for each key frame. From the annotations received for each keyframe, we pick the ones that have a weight of greater than 0.97. We use these words to create a summary for the video in its entirety. The keyframes are retrieved using OpenIMAJ library. The GetSummary function is called for every keyframe.

Code is available at http://github.com/rah59/BigDataSpring2017 under Lab Assignment #3
