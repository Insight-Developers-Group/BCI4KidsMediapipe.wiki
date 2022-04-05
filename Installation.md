Instructions for how to install and run InSight for the first time on a Windows machine.

1. Clone the Github repository to your local machine. 

2. Download ([Python version 3.7.7](https://www.python.org/downloads/release/python-377/)). When prompted during installation select "Add Python 3.7 to PATH".

3. Ensure that pip was installed by typing `$ pip --version` into your command prompt. Pip should have been installed with the Python 3.7.7 installation. 

4. Upgrade pip wheels by typing `$ pip install --upgrade pip setuptools wheels` into your command prompt (This is necessary for installing MediaPipe using pip). 

5. Install backend dependencies by typing the following commands into your command prompt:
* `$ pip install numpy==1.19.5`
* `$ pip install websockets==10.1`
* `$ pip install pandas==1.3.5`
* `$ pip install pillow==9.0.0`
* `$ pip install tensorflow==2.4.1`
* `$ pip install mediapipe==0.8.9.1`
* `$ pip install opencv-python==4.5.5.64`
* `$ pip install scikit-learn==0.20.3`

Version list:


dependencies:
