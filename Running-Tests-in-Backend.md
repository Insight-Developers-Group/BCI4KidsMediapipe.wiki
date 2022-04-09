Backend tests can be found in the following directory: `BCI4KidsMediapipe/Python_Backend/testing/`

The backend tests can all be run as a suite as follows:
1. Make sure you are in the directory `BCI4KidsMediapipe/Python_Backend/testing/`
2. Execute the following in the bash terminal to execute the testing script: `./runBackendTests.sh`

Additionally testing for individual modules can be executed as follows:
1. Make sure you are in the directory `BCI4KidsMediapipe/Python_Backend/testing/`
2. Execute any of the following commands to test its given component

    * **Main Runner unit tests:** `python -m unittest test_mainrunner.py`
    * **State Generator unit tests:** `python -m unittest test_state_generator.py`
    * **Answer Generator unit tests:** `python -m unittest answer_generator_generator.py`