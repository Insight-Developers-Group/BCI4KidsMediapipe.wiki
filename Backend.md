![Basic diagram of backend system](https://i.imgur.com/rbHTCjD.png)

# Main Runner
The MainRunner acts as the main backend server for the Insight system and is responsible for bringing all the parts of the system together in a controlled fashion. The Main Runner will open up a WebSocket listening on port 8765 using an Asyncio server. This WebSocket allows for back and forth communication between the JavaScript frontend and the Main Runner. The primary function of the Main Runner is to receive image data from the frontend through the WebSocket, and then have this data converted into an OpenCV format. This data can then be passed into the DFGenerator where it will get the landmark data for the received image. Then the Main Runner passes this data into a StateGenerator to get the state of the received image. Then the states can be passed into an AnswerGenerator and this will produce an answer for the Main Runner to pass to the frontend. Once the Main Runner has an answer it is ready to pass along to the frontend it will format it into a JSON format and send it over to the WebSocket. 

The Main Runner has 6 main functions:
* **compareIrisLandmarks**: This function takes in parameters of irisLandmarks, eyeLandmarks, and eyeAnchors which are key parts of the eye tracking data that can be captured with Mediapipe. This function will then compute the deltas for a series of points around the eye, and then return a list of these deltas. 
* **process_image**: This function takes in 1 parameter of image_data which is a tuple consisting of a mode, and the image data. The function is then split to different handling for Face or Iris tracking modes. In face tracking mode the function passes the image data into the DFGenerator to get the dataframe from the image_data. Then this is passed along to the state generator and then into the answer generator to produce an answer as output. In iris tracking mode the function will begin by getting the iris landmark info, and then get a list of deltas from that landmark data. Then this list of deltas is added to a queue so that a series of deltas can be evaluated to give an answer to return to the frontend.
* **convert_image**: This function takes in 1 parameter of im which is an image in Pillow format. This function will then convert the image into an OpenCV format and return it.
* **recv_image**: This function takes in 1 parameter of WebSocket which is the WebSocket being used for communication. This function will receive JSON data from the frontend, and parse it into its useful parts. It will then convert the image and produce an answer according to the mode being used. The function will then form this answer into a JSON format and send it back to the frontend. This function is run continuously as the backend receives images acting as the main body of the Asyncio server. 
* **start_websocket**: This function acts to start the websocket and cause the `recv_image` function to run forever. This function will have the websocket opened on localhost listening on port 8765.
* **main**: Main will start the Asyncio server running the `start_websocket` function

**Global Variables**:
The Main Runner has global variables that are implemented in the form of ContextVar variables. They are as follows:
* **current_answer**: holds the current answer that has been given to the frontend.
* **iris_data_queue**: holds a queue of iris deltas that will be evaluated to generate an answer. This queue's size is set by the MAX_SIZE_IRIRS_DATA_QUEUE variable.
* **answer_response_counter**: a variable used to skip un-needed executions to save on CPU cycles.

**Machine Learning Models**:
The machine learning models that are being used can be changed within the Main Runner. The definition of variables `facial_state_generator` and `iris_state_generator` are instantiated with paths to models that are being used by default. These paths can be changed to specify a different model to use.

**Errors**:
There are several error messages that can be brought up when running the Main Runner:
* _There was an error with the JSON data from the frontend_: This indicates that the message from the frontend was not in a good JSON format and could not be decoded properly. This error is directly tied to the json.JSONDecodeError exception.
* _Something is wrong with the received mode type, defaulting to face tracking._: This error message indicates that the mode that was recieved from the frontend was not one of "face" or "iris", and the system has defaulted to trying face tracking.
* _exception occurred._: This error message indicates that when running the `process_image` function there was an exception that was raised that was not caught.
* _There was an error with that image and it could not be decoded and opened as an image_: This error message is directly attributed with the UnidentifiedImageError, ValueError and TypeError exceptions, and is most likely to occur when opening an image. It can also be raised if there is another TypeError or ValueError encountered along the path of execution.
* _There was an error decoding the image data in base64_: This error is directly attributed to the binascii.Error exception and indicates that the data that was received from the server could not be decoded in base64. Please ensure that the received data has not been corrupted and is properly formatted.

# Landmark Generator
The Dataframe Generator takes in an image and uses the MediaPipe library to gather facial or iris landmarks from that image. Those landmarks are then put into a data frame and sent to the State Generator. Each facial landmark is composed of an x, y, and z value. The x and y values are normalized to [0.0, 1.0], while the z value represents the landmark depth with the depth at the center of the head being the origin. 

Along with collecting facial and iris landmarks the Dataframe Generator also handles two errors. The Dataframe Generator will return a NoFaceDetectedExpection when no face is detected by MediaPipe and will return a MultiFaceDetectedException when two or more faces are detected by MediaPipe. These two checks are done using [MediaPipe’s face detection](https://google.github.io/mediapipe/solutions/face_detection.html). 

## Facial DataFrame Generator

The Facial Dataframe Generator utilizes 468 facial landmarks and uses MediaPipe’s built-in [mulit_face_landmarks collection](https://google.github.io/mediapipe/solutions/face_mesh.html).  

The Facial Dataframe Generator has 2 main functions:
* **get_face_landmarks**: This function takes an image and returns a dataframe containing 468 landmarks. The function starts by checking for the NoFaceDetected and MutiFaceDetected exceptions, it then uses MediaPipe’s multi_face_landmarks to extract the needed landmarks. Those landmarks are then placed in a pandas dataframe. 
* **display_debug_image**: This function takes in the facial landmark data and the original image. The function then draws the facial landmarks onto the image and opens the image in a window. This can be helpful when debugging a single image. 

## Iris DataFrame Generator

The Iris Dataframe Generator utilizes 48 iris landmarks by [calculating the iris landmarks from the multi_face_landmarks collection](https://github.com/Rassibassi/mediapipeDemos/blob/main/iris.py), and including a subset of the multi_face_landmarks collection. The subset of data points that are included from the muti_face_landmkars collection can be changed by adding data points to the POINTS_IDX variable. Currently points 33, 133, 362, and 263 have been included from the multi_face_landmarks collection.

The image below shows the landmarks being collected for the iris tracking. 

![Image displaying the collected iris landmarks](https://i.imgur.com/vWJ4iqK.png)

The Iris Dataframe Generator has 2 main functions:
* **get_iris_landmarks**: This function takes an image and returns a dataframe containing 48 landmarks. The function starts by checking for the NoFaceDetected and MutiFaceDetected exceptions, it then uses MediaPipe’s multi_face_landmarks to calculate the iris landmarks and includes a subset of the data points from the multi_face_landmarks collection. Those landmarks are then placed in a pandas dataframe. 
* **display_debug_image**: This function takes in the iris landmark data and the original image. The function then draws the iris landmarks onto the image and opens the image in a window. This can be helpful when debugging a single image. 


# State Generator
The state generator takes in a dataframe specific to the type of model being used and produces a state based off of a predetermined model. The state generator is provided with a model path given to it in the constructor. There are two types of state generators: State-Based State Generator, Action-Based State Generator. 

## State-Based State Generator
The state based state generator takes in a PKL file which is given as the `model_path` in the constructor, it also takes in a `model_type`, this corresponds to which states need to be generated. For example, in face mode, the states that can be generated are `["NEUTRAL", "SMILE", "FROWN"]`, whereas for iris mode in state based there is: `["EYES_UP", "EYES_DOWN", "EYES_CENTRE", "EYES_LEFT", "EYES_RIGHT"]`

The Constructor will raise a value error if the model type is not `FACE` or `IRIS`.

The methods present in this class are: 
1. get_model_path: returns the path provided to the model
2. get_model_type: returns the type of the model
3. get_state: this requires an image DataFrame to be passed into it, it then loads the pickle model file and runs a prediction function on the model, this produces an index which allows us to index into the state list so the meaningful value is returned. (This indicates the ordering of the states must match the indexes produced by the model).

## Action-Based State Generator
The action based state generator takes in a h5 file which contains the weights needed for an LSTM sequential model is given as the `model_path` in the constructor, as well as a sequence length, which defines how many frames are given to the intake of the model, defining the input shape. 
The Constructor will raise a value error if the sequence length is less than 0.

The methods present in this class are: 

1. get_model_path: returns the path provided to the model
2. get_sequence_length: returns the sequence length
3. get_state: this requires a list of lists containing the landmarks from the iris df generator. It then creates a sequential model, loads the weights and runs a prediction function on the model, this produces a series of confidences which we take the index of the most confident value, i.e. the max, which allows us to index into the state list so the meaningful value is returned. (This indicates the ordering of the states must match the indexes produced by the model).


# Answer Generator
The Answer Generator takes the states generated by the State Generator and uses them to determine what answer should be sent to the frontend. The Answer Generator is split into two classes, the Iris Answer Generator, and the Facial Answer Generator, these classes generate answers for the iris and facial tracking respectively. 

## Facial Answer Generator

The Facial Answer Generator generates an answer using an ensemble classifier. How this works in practice is that the Facial Answer Generator queues the last 30 states generated by the State Generator and if 25 of those frames are the “Frown” state then the Answer Generator will return “No”, and if 25 of those frames are the “Yes” state then the Answer Generator will return “Yes”. Otherwise, the Answer Generator will return “Undefined”. 

![Ensemble classifier diagram](https://i.imgur.com/tyjAn2L.png)

## Iris Answer Generator

The Iris Answer Generator also works by generating an answer using an ensemble classifier. How this works in practice is that the Iris Answer Generator queues the last 3 states generated by the State Generator and if 3 of those frames are the “Left/Right” action then the Answer Generator will return “No” and if 1 of those frames are the “Up/Down” action then the Answer generator will return “Yes”. Otherwise, the Answer Generator will return “Undefined”. The queue size is much smaller for the Iris Answer Generator when compared to the Facial Answer Generator because we wanted the Iris Answer Generator to be more sensitive to the states being generated by the State Generator. 

The Facial & Iris Answer Generators each have 4 main functions:
* **clear_queue**: This function reinitializes the queue to a size of 30 for the Facial Answer Generator and 3 for the Iris Answer Generator.
* **add_frame_to_queue**: This function takes in a new state from the State Generator and pushes it into the queue. The function then pops the first state from the queue. 
* **determine_series**: This function takes in two parameters. The first parameter, state, can be “Yes” or “No”. If state is set to “Yes” determine_series will check for a yes series, if state is set to “No” determine_serires will check for a “No” series. The second parameter is the number of frames that are required to create a series. The function then traverses the queue and checks if there are enough states of the specified type (“Yes” or “No”). If there are enough frames of the specified type then the function returns true, false otherwise. 
* **determine_answer**: This function calls the determine_series function and returns “Yes”, “No”, or “Undefined” depending on if a “Yes” or “No” series was present. 

The Facial & Iris Answer Generators each have 3 tuning variables:
* **QUEUE_SIZE**: This is the number of states that the Answer Generator will queue from the State Generator. 
* **NUM_OF_FRAMES_TO_CREATE_YES_SERIES**: This is the number of “Yes” states that must be in the queue for the determine_series function to return true for a yes series. 
* **NUM_OF_FRAMES_TO_CREATE_NO_SERIES**: This is the number of “No” states that must be in the queue for the determine_series function to return true for a no series. 
Tuning these three variables can make it easier or harder for a particular state to get triggered. They can also be used to reduce the impact that outlier states from the State Generator have on what answer is generated. 
