The dummy server is meant to be used as an alternate form of data intake that can then be used to train a machine learning model at the same framerate that the actual system runs at. The dummy server is to be run with the frontend and will capture the frames received from the frontend in a format that is compatible with the training notebooks.

The dummy server can be found in the following directory: `BCI4KidsMediapipe/Python_Backend/`

The dummy server can be run and used as follows:
1. Make sure you are in the directory `BCI4KidsMediapipe/Python_Backend/`
2. Execute the following in the terminal: `python dummy_server.py output_path action_name sequence_length number_of_sequences`
    The variables of **output_path action_name sequence_length** and **number_of_sequences** should be set as follows:
    * **output_path**: Name of the folder that files will be output to.
    * **action_name**: Name of the action being captured. eg. yes
    * **sequence_length**: How many frames will be captured for each given video
    * **number_of_sequences**: Number of videos to be captured
3. In a sepearate terminal navigate to the frontend directory: `BCI4KidsMediapipe/Frontend/insight/`
4. Run `npm start` to start the frontend.
5. Once the frontend starts up, quickly select the mode to be used (face or iris) and begin performing the action until the dummy server halts.

Once data has been captured it will require a small amount of massaging in order to make it uniform for use with the training notebook. In the specified output folder you will find 2 subfolders: IRIS and FACE. Open the one that is appropriate for the data you were capturing for training and you will find a folder with the specified action name. This folder or its contents can be moved to another folder for easier use with the training notebook.

Some further modifications may be needed if you wish to combine multiple captures from the dummy server for one training action. Within the action's folder you will find X sub-folder where X was the number of videos captured. These folders may need to be renamed so that the combined output from the multiple captures creates a sequence of videos from 1-X where X is the total number of videos captured. In simpler terms, rename the video folders so that the action's folders from multiple outputs can be merged together without conflicts.

These actions can then be put into one parent folder which will be used to create a model with the training notebook. An example of this is a parent folder "example" with 3 sub-folders, "yes", "neutral", and "no". Each of these sub-folders contain sub-folders 1-50 for 50 videos captured for each action.