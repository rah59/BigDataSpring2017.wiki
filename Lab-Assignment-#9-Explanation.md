1) Tensorflow Programming
The goal was to implement a CNN model using Tensorflow for image classification in a dataset.

The dataset that I chose was the CIFAR-10 dataset.

The CIFAR-10 dataset consists of 60000 32x32 color images in 10 classes, with 6000 images per class. There are 50000 training images and 10000 test images.

Following are the classes in the dataset. The classes are completely mutually exclusive. There is no overlap between automobiles and trucks.

Airplane
Automobile
Bird
Cat
Deer
Dog
Frog
Horse
Ship
Truck

I chose to use the Keras API to perform some of the operations in this program. Keras is a high-level neural networks API, written in Python and capable of running on top of TensorFlow. Keras was installed in a seperate virtual environment along with Python 2.7.

The training took an enormous amount of time.

Following are the tensorboard captures of the classification.













2) Client App incorporating Clarifai API
The project was to develop a Web-based Application for Visual Question Answering that can take input from a conversation UI and feed it to a client app that can stream to a web UI. I continued to use the Animals Genie app that was provided for Google conversational device. However, I implemented a new model in Clarifai to classify the provided images into four concepts animal, horse, cat and dog. The Client App used this model and the search function with concept API function to get a listing of images that Clarifai thought matched the model. These images were streamed to the web UI.

Code is available at http://github.com/rah59/BigDataSpring2017 under Lab Assignment #9