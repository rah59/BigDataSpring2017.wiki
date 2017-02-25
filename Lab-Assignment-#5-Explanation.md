1) Spark Programming

For this exercise, I continue to use the dataset referred to as the senthil face database that comes from http://www.geocities.ws/senthilirtt/Senthil%20Face%20Database%20Version1

The senthil face database contains 80 color face images of 5 people (all are men), including frontal views of faces with different facial expressions, occlusions and brightness conditions. Each person has 16 different images. The face portion of the image is manually cropped to 140 x 188 pixels and then it is normalized. (Source:http://www.geocities.ws/senthilirtt/Senthil%20Face%20Database%20Version1)

We are borrowing code from Tutorial #4 to extract Key Descriptors from the Training set, which includes 13 facial images of 5 people, totaling 65 images. With the Key descriptors we will form a 'K' cluster of 100. Then we train a **random forest model** to classify the images into 5 classes. The model is saved into the data/model folder. 

Following is the classification output when the model was applied on the test data.

file:/C:/Users/Raj Anantharaman/Documents/CS5542/Tutorial4/cam_image_classification/data/test/S1/14.tif Predicting test image : S1 as S5

file:/C:/Users/Raj Anantharaman/Documents/CS5542/Tutorial4/cam_image_classification/data/test/S1/15.tif Predicting test image : S1 as S1

file:/C:/Users/Raj Anantharaman/Documents/CS5542/Tutorial4/cam_image_classification/data/test/S1/16.tif Predicting test image : S1 as S1

file:/C:/Users/Raj Anantharaman/Documents/CS5542/Tutorial4/cam_image_classification/data/test/S2/14.tif Predicting test image : S2 as S2

file:/C:/Users/Raj Anantharaman/Documents/CS5542/Tutorial4/cam_image_classification/data/test/S2/15.tif Predicting test image : S2 as S2

file:/C:/Users/Raj Anantharaman/Documents/CS5542/Tutorial4/cam_image_classification/data/test/S2/16.tif Predicting test image : S2 as S2

file:/C:/Users/Raj Anantharaman/Documents/CS5542/Tutorial4/cam_image_classification/data/test/S3/14.tif Predicting test image : S3 as S3

file:/C:/Users/Raj Anantharaman/Documents/CS5542/Tutorial4/cam_image_classification/data/test/S3/15.tif Predicting test image : S3 as S3

file:/C:/Users/Raj Anantharaman/Documents/CS5542/Tutorial4/cam_image_classification/data/test/S3/16.tif Predicting test image : S3 as S3

file:/C:/Users/Raj Anantharaman/Documents/CS5542/Tutorial4/cam_image_classification/data/test/S4/14.tif Predicting test image : S4 as S5

file:/C:/Users/Raj Anantharaman/Documents/CS5542/Tutorial4/cam_image_classification/data/test/S4/15.tif Predicting test image : S4 as S2

file:/C:/Users/Raj Anantharaman/Documents/CS5542/Tutorial4/cam_image_classification/data/test/S4/16.tif Predicting test image : S4 as S4

file:/C:/Users/Raj Anantharaman/Documents/CS5542/Tutorial4/cam_image_classification/data/test/S5/14.tif Predicting test image : S5 as S5

file:/C:/Users/Raj Anantharaman/Documents/CS5542/Tutorial4/cam_image_classification/data/test/S5/15.tif Predicting test image : S5 as S3

file:/C:/Users/Raj Anantharaman/Documents/CS5542/Tutorial4/cam_image_classification/data/test/S5/16.tif Predicting test image : S5 as S5

|=================== Confusion matrix ========================== 

2.0 0.0 0.0 0.0 1.0
0.0 3.0 0.0 0.0 0.0
0.0 0.0 3.0 0.0 0.0
0.0 1.0 0.0 1.0 1.0
0.0 0.0 1.0 0.0 2.0
0.7333333333333333

So the accuracy of classification was 73.33%

2) Client Application using Spark API 

First, We use unfiltered to create a server listening on a port(8080) to handle incoming requests for image classification services using the model that we generated in Q1. 

We create a web client using standard HTML/CSS and jQuery. The webclient lets the user pick an image to send to the classification model using the Spark API. The webpage is shown below. The images are of the 5 people(classes) in the dataset. The model provides the right class 73.33% of the time as defined by the accuracy calculation above. For some reason, this code is straight forward but the result is not coming back to jQuery function, for it to hide the spinner and show the text message. The intelliJ console shows the right class.

3) I have started creating a simple api.ai conversational UI to allow users to schedule an appointment with their doctor. Following is the request and response as seen on the web simulator.

02/25/2017 @ 2:51PM

**Request**

{
    "query": "dr. Smith",
    "accessToken": "ya29.Glv9A5UdAj1G-LhrzId8gV2CaL53TQzZzbLslhNZPS4HvGTuVltLgdx8csWzVlxnfOdk5dBkEhl-5KFvZJLLl3VnZU3r3oCrk3OYFtA1tM46KSTXQ74oNmz6eGBl",
    "expectUserResponse": true,
    "conversationToken": "CiZDIzU4Y..."content_copy,
    "debugInfo": {
        "assistantToAgentDebug": {
            "assistantToAgentJson": {
                "user": {
                    "user_id": "qq2Z9iCwpGgTgkCXTM6yKHhwkaN/3WYUzFWtaXERAK8="
                },
                "conversation": {
                    "conversation_id": "1488055888102",
                    "type": 2,
                    "conversation_token": "[\"8acffb88-5270-4e71-96a4-8b8a5f7f9e42_id_dialog_context\",\"book_doctor_dialog_context\",\"book_doctor_dialog_params_providers\"]"
                },
                "inputs": [
                    {
                        "intent": "assistant.intent.action.TEXT",
                        "raw_inputs": [
                            {
                                "input_type": 2,
                                "query": "dr. Smith",
                                "annotation_sets": []
                            }
                        ],
                        "arguments": [
                            {
                                "name": "text",
                                "raw_text": "dr. Smith",
                                "text_value": "dr. Smith"
                            }
                        ]
                    }
                ],
                "surface": {
                    "capabilities": [
                        {
                            "name": "actions.capability.AUDIO_INPUT"
                        },
                        {
                            "name": "actions.capability.AUDIO_OUTPUT"
                        }
                    ]
                }
            }
        }
    }
}

**Response**

{
    "response": "Hope you feel better! Booking your visit with Dr. Richard Smith for 2017-02-26 at 10:00:00\n",
    "expectUserResponse": true,
    "conversationToken": "CiZDIzU4Y..."content_copy,
    "audioResponse": "//NExAASI..."content_copy,
    "debugInfo": {
        "agentToAssistantDebug": {
            "agentToAssistantJson": {
                "conversation_token": "[]",
                "expect_user_response": true,
                "expected_inputs": [
                    {
                        "input_prompt": {
                            "initial_prompts": [
                                {
                                    "text_to_speech": "Hope you feel better! Booking your visit with Dr. Richard Smith for 2017-02-26 at 10:00:00"
                                }
                            ],
                            "no_match_prompts": [],
                            "no_input_prompts": []
                        },
                        "possible_intents": [
                            {
                                "intent": "assistant.intent.action.TEXT"
                            }
                        ],
                        "speech_biasing_hints": [
                            "$providers"
                        ]
                    }
                ]
            }
        }
    }
}

Screenshots of the web simulator are below.

![](https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20Assignment%20%235/documentation/Screen%20Shot%202017-02-25%20at%202.48.49%20PM.png)

![](https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20Assignment%20%235/documentation/Screen%20Shot%202017-02-25%20at%202.49.24%20PM.png)

Code is available at http://github.com/rah59/BigDataSpring2017 under Lab Assignment #5