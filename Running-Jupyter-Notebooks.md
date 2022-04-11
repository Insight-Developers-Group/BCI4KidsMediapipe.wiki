# Data Collection Scripts
## Face Mesh

### From Camera
**File Path:** `Machine_Learning_Model/training-scripts/face_training_data_collector.py`

**Usage:** `python face_training_data_collector.py -o FILENAME` This will open up a cv2 window - press `q` to quit and exit the program

**Output:** A csv file of 468 unique facemesh points (x0, y0,z0 to x467, y467,z467) with each line being one frame moment in time. 

Name the output file according to the state you are performing during the collection.

### Still Image
**File Path:** `Machine_Learning_Model/Generate_landmarks.py`

**Usage:** `python Generate_landmarks.py -o OUTPUT_FILE -i INPUT_IMAGE` This will open up a cv2 window showing the facemesh on the image- press `q` to quit and exit the program. 

**Output:** A csv file of 468 unique facemesh points (x0, y0,z0 to x467, y467,z467) with one line of data from the image.

### Action Based
**File Path:** `Machine_Learning_Model/Action_template/TrainingScript/trainFaceAction.py`

**Usage:** `python trainFace.py -o OUTPUT_DIR -s1 STATE_1 -s2 STATE_2 -seqNo NUM_VIDEOS -seqLen LENGTH_OF_VIDEO` This will open a cv2 window and then capture seqNo videos each seqLen in length, there will be a screen at the top telling you which action to do.

**Output:** A Folder with the following directory structure:
```
OUTPUT_DIR
|___ STATE_1
     |___ 0
          |___ 2.npy
          ...
          |___ LENGTH_OF_VIDEO.npy
     ...
     |___ NUM_VIDEOS
          |___ 2.npy
          ...
          |___ LENGTH_OF_VIDEO.npy
|___ STATE_2
     |___ 0
          |___ 2.npy
          ...
          |___ LENGTH_OF_VIDEO.npy
     ...
     |___ NUM_VIDEOS
          |___ 2.npy
          ...
          |___ LENGTH_OF_VIDEO.npy

```
Each numpy file is an array of the facemesh points. 

#### OPTIONAL: Usage for processing image without CV2 Image window popup
**File Path:** `Machine_Learning_Model/pic_to_facemesh.py`

**Usage:** `python pic_to_facemesh.py -o OUTPUT_FILE -i INPUT_IMAGE` 

**Output:** A csv file of 468 unique facemesh points (x0, y0,z0 to x467, y467,z467) with one line of data from the image.

## Iris 
## State Based
**File Path:** `Machine_Learning_Model/training-scripts/iris_training_data_collector.py`

**Usage:** `iris_training_data_collector.py -o FILENAME` This will open up a cv2 window - press `q` to quit and exit the program

**Output:** A csv file of 48 unique facemesh points (x0, y0,z0 to x47, y47,z47) with each line being one frame moment in time. 

Name the output file according to the state you are performing during the collection.

## Action Based
**File Path:** `Machine_Learning_Model/Action_template/TrainingScript/trainFaceAction.py`

**Usage:** `python trainEyes.py -o OUTPUT_DIR -s1 STATE_1 -s2 STATE_2 -s3 STATE_3 -seqNo NUM_VIDEOS -seqLen LENGTH_OF_VIDEO` This will open a cv2 window and then capture seqNo videos each seqLen in length, there will be a screen at the top telling you which action to do.

**Output:** A Folder with the following directory structure:
```
OUTPUT_DIR
|___ STATE_1
     |___ 0
          |___ 2.npy
          ...
          |___ LENGTH_OF_VIDEO.npy
     ...
     |___ NUM_VIDEOS
          |___ 2.npy
          ...
          |___ LENGTH_OF_VIDEO.npy
|___ STATE_2
     |___ 0
          |___ 2.npy
          ...
          |___ LENGTH_OF_VIDEO.npy
     ...
     |___ NUM_VIDEOS
          |___ 2.npy
          ...
          |___ LENGTH_OF_VIDEO.npy
|___ STATE_3
     |___ 0
          |___ 2.npy
          ...
          |___ LENGTH_OF_VIDEO.npy
     ...
     |___ NUM_VIDEOS
          |___ 2.npy
          ...
          |___ LENGTH_OF_VIDEO.npy

```
Each numpy file is an array of the iris landmark points. 


# Training Notebooks 
## Face
### Action Based
**File Path:** `Machine_Learning_Model/Action_template/face_action_training.ipynb`
Important Notes
1. First Cell Ensures the version of tensorflow 
2. Cell 3 Change the Following: 

Path to the folder you collected data with: `DATA_PATH = os.path.join('OUTPUT_DIR')`

Actions to states specified in collection: `actions = np.array(['STATE_1', 'STATE_2' ])`

no_sequences to seqNo defined in collection: `no_sequences = seqNo`

sequence_length to seqLen defined in collection: `sequence_length = seqLen`

3. Check the shape of the data and note the last 2 values for step 4
![image](https://user-images.githubusercontent.com/17505633/162800514-a5582873-f48d-4274-a256-837e027a2b86.png)

4. Update the Sequential model to have the same shape (here we update it to have 28 and 1404 (1404 should stay consistent)
![image](https://user-images.githubusercontent.com/17505633/162800645-5dd57e77-16df-4149-848f-e791686c3b0d.png)

The rest of the cells train the models and plot the confusion matrices of each k-fold
5. this statement `model.save('action_face.h5')` is the name of the model which is referenced in the actual testing, make sure this is updated with whichever name you choose when you load it back:
![image](https://user-images.githubusercontent.com/17505633/162802123-52d88e67-a57f-4a45-8c1b-75c38930f205.png)

6. The Last Cell is a quick test which opens a CV2 image window to test the states. the length of intake has to be updated with the seqLen:

![image](https://user-images.githubusercontent.com/17505633/162801316-426dfe3f-06cb-4913-9485-7689982e40ae.png)

here sequence is defined with the last 28 frames as 28 was the value from step 3


### State Based - Current Usage
**File Path:** `Machine_Learning_Model/Facial Model Training.ipynb`
1. Update the filenames in the lists with the csvs for each state you've created
![image](https://user-images.githubusercontent.com/17505633/162803163-cb79fb26-c10b-4aeb-81e2-fa1ef4b4dfe2.png)
2. There are multiple pipelines available - currently only the Gradient boosting model is used
3. Save the model with a meaningful name and ensure its loaded back with the correct name:
![image](https://user-images.githubusercontent.com/17505633/162803412-407f842e-831a-4178-9f88-81964ffe7575.png)
4. The last cell opens a quick test with cv2, displaying the index of the state (i.e. if neutral was 0 then 0 is displayed when neutral is detected)



## Iris
### Action Based - Current Usage
**File Path:** `Machine_Learning_Model/Action_template/Iris_action_training_testing-Copy1.ipynb`
Important Notes
1. First Cell Ensures the version of tensorflow 
2. Cell 3 Change the Following: 

Path to the folder you collected data with: `DATA_PATH = os.path.join('OUTPUT_DIR')`

Actions to states specified in collection: `actions = np.array(['STATE_1', 'STATE_2', 'STATE_3' ])`

no_sequences to seqNo defined in collection: `no_sequences = seqNo`

sequence_length to seqLen defined in collection: `sequence_length = seqLen`

3. Check the shape of the data and note the last 2 values for step 4
!![image](https://user-images.githubusercontent.com/17505633/162801804-ad357b12-fd2b-4e08-886f-0c72e7b3a376.png)

4. Update the Sequential model to have the same shape (here we update it to have 49 and 303 (303 should stay consistent)
![image](https://user-images.githubusercontent.com/17505633/162801896-ccbe6a69-9707-44db-bccb-c49975b527c7.png)

The rest of the cells train the models and plot the confusion matrices of each k-fold

5. this statement `model.save('IRIS48_landmark_delta_yes_neutral_no_1.h5')` is the name of the model which is referenced in the actual testing, make sure this is updated with whichever name you choose when you load it back:
![image](https://user-images.githubusercontent.com/17505633/162802253-cbb4a736-39f3-4763-a908-397c78001543.png)


6. The Cell defining function `main2` is a quick test which opens a CV2 image window to test the actions. 


