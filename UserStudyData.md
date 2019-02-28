# Recorded data during the user-study

## **Quantitative data**

**Throughout the user-study the following quantitative data is logged and outputted to the Logs directory:**

Task Type: The current condition that's being measured.

Timer: A timestamp that shows the current time the data was logged.

Successful selection: A boolean that tells us whether the user successfully selected the block or it disappeared.

Spawn Speed: The rate at which the cubes are spawning.

Destroy Speed: The rate at which the cubes are disappearing.

Amount Spawned: The amount of cubes being spawned at a time. (This should always be 1)

Heart Rate: The users current heart rate.

Reaction Rate: How long it took for the user to select the cube once it spawned.

VR user Head Movement: The amount of head movement from the user when making a selection.

VR user Hand-movement: The amount of hand movement from the VR user.

AR user Hand-movement: The amount of hand movement from the AR user.

## **Qualitative data**
After each task participants fill out a questionnaire ranking statements 1-5 (not at all - very). Prior/Post user-study questions are also asked to gather information about participants.

****[Qualitative Questions document](https://docs.google.com/document/d/1_lg3biYBGhH6JznjM7b4p8sDFqMq73yH65rZ9xE_dPg/edit?usp=sharing)****


## **Documentation**
C# is able to communicate with a python script by automatically running a process of the Python program on start. The Python program outputs the Zephyr Bioharness HR data to a .txt file (every 1s). This .txt file is read from readPythonData script (each 1s) and the HR data is retrieved. Data is then synced across the server/client using command and RPC calls.

Class: **readPythonData**: This class handles retrieving HR data from the BH Python script

Parameter  |    Default    |    Description
-----------| ------------- | ---------------
HR_DATA_ENABLED | False (VR Branch) True (AR Branch) | | Whether the HR Data is being logged from the local user or a networked user.
DELAY | 1 | How long the .txt file containing the HR data is read 
processStarted | false | Reference to whether the Python file has started
pyApp | Null Process | Reference to the python application process
data | Empty | A synchronized variable that syncs the HR data over the network.

Method       |   Parameters   |    Description
-------------| -------------- | ---------------
Update() | None | Starts the python application, retrieves data from output.txt and then synchronizes the data.
OnApplicationQuit() | None | Automatically kills the Python script when the Unity program exists.

