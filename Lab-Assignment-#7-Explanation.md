1) Tensorflow Programming

The goal was to use the Boston housing dataset and use Tensorflow to create a Linear regression model. 

The Boston dataset has 14 different variables for 500 houses. I chose to use 10 of the variables and split up the dataset into a training dataset of 400 and a test dataset of 100. I converted the dataset to a CSV file.

I used the pandas library to read the CSV into a numpy array. To utilize the time that was available after wrestling with getting tensorflow to install in virtualenv correctly, I chose to implement a Linear regression model with one X and one Y. I chose to create a model to see the relation between "**age of a home**" and its "**price**".

Graphs were created using the matplotlib library and snapshots of the model when applied to age vs price are provided below.

![](https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20Assignment%20%237/Documentation/Screenshot%20from%202017-03-08%2016_20_33.png)

![](https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20Assignment%20%237/Documentation/Screenshot%20from%202017-03-08%2016_20_55.png)

The model indicates that as the age of the home increases, the price decreases.

Following is a snapshot of the training cost and testing cost that is associated with the model.

![](https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20Assignment%20%237/Documentation/Screenshot%20from%202017-03-08%2016_24_55.png)

Code is available at http://github.com/rah59/BigDataSpring2017 under Lab Assignment #7