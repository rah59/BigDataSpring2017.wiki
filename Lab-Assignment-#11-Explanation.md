1) Tensorflow Programming - Show and Tell Model

My data for this includes 21 images with captions provided for each of the 21 images. To train the model we will need to provide training data in native TFRecord format. To create the sharded data, we use build_data.py

When we are done with this, we have 2 training, 1 validation and 1 testing file in the tfdata folder.

The Inception v3 checkpoint provided with the code will only be used for initializing the parameters of the Show and Tell model. To train the model, we run the evaluation script. I find that consistently i am running out of memory when i am trying to run the script. Not sure how to circumvent this problem.

The goal was to run the show and tell trained mdoel to run it to detect caption for the belgian waffle and pancake images below. But I have not been able to generate the caption as i ran out of memory.

Essentially, i have not been able to run the model successfully on my CPU machine.