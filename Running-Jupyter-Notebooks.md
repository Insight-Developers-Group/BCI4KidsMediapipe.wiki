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

## Action Based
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

### 