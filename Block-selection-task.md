The 'blockSelectionTask' script handles the core functionality of the block selection user-study task. The task consists of three conditions: DEFAULT_VALUES; Maintains a constant value throughout the task, HOLOLENS_MANIPULATION_FULL; The Hololens user manipulates task difficulty and uses HR activity & other additional data to make their decisions, HOLOLENS_MANIPULATION_LIMITED; The hololens user manipulates the task difficulty without any additional data.

Class: **blockSelectionTask**

Parameter  |    Default    |    Description
-----------| ------------- | ---------------
SPAWN_SPEED | 1 | The speed at which the blocks spawn at (per second)
DESTROY_SPEED | 2 | The speed at which the blocks disappear at (per second)
SPAWN_AMOUNT | 1 | The amount of blocks spawned at a given time (This remains constant throughout the study)
BLOCK_SPAWN_LIMIT | 100 | The amount of blocks spawned throughout the task
popupPrefab | popupPrefab | Stores a reference to the cube gameobject that spawns
cubeParent | None | popupPrefabs parent. (The table)
TASK_DIFFICULTY | 0 | A small equation that calculates the difficulty of the task (D = (100F / (SS + DS)) * SA
TaskType | HOLOLENS_MANIPULATION | An enum that keeps a reference of the current task type set
csvWriter | None | A reference to the csvWriter class that allows us to log data to a .csv file
blocksSpawned | 0 | A reference to how many blocks have been spawned
positions | [0,0] | A multi-dimensional (4x4) array that stores each possible spawn location on the table
activePositions | None | Keeps track of which positions are currently active (so 2 blocks don't spawn in the same position)
activeCubes | None | Keeps track of the current active spawned cubes
reactionRate | 0 | Logs the reaction rate of the user for each selected cube
playerWithHRData | None | Keeps track of which user is logging the HR data
increaseDifficulty | false | Difficulty increases throughout the task
started | false | Whether the task has started or not

Method       |   Parameters   |    Description
-------------| -------------- | ---------------
Start() | None | Initializes several variables mentioned above
SpawnCube() | None | Randomly selects an active position and spawns a new cube
CmdspawnCube() | Obj: The cube recently instantiated, randomNum: the spawn position of the cube | Spawns the cube onto the server.
findPlayerWithHRData() | None | Searchers for the user who's hosting the HR data
collectData() | successful (Whether the user was successful selecting the cube or the cube disappeared and the user was unsuccessful | Records logged data to csvWriter array
onSelect() | Obj: the object selected | Checks when the object has been selected, removes the object from activeCubes/activePosition array and destroys the object
handleAutomtaicSpawn() | None | Spawns a new cube every '' seconds
CmdForceRemoval() | None | After the task is complete forcefully remove any remaining cubes
CmdSyncCubes() | None | Synchronizes the transparency of the cube through the network. (Gives the user feedback of how long they have before the cube disappears
ResetTask() | None | Completely resets the task, all variables, and data

Class: **syncHololensData** : When the AR user changes the spawn/destroy speed in the task, this class is responsible for synchronizing the data over the network.

Parameter  |    Default    |    Description
-----------| ------------- | ---------------
Spawn Speed Sync, Destroy Speed Sync, Spawn Amount Sync | 0 | Synchronized variables that determine the difficulty of the task.
Task_Type | Empty | A string that tells the Hololens client which task is currently active
Spawn speed, Destroy Speed, Spawn Amount | 0 | Local variables that determine the difficulty of the task.

Method       |   Parameters   |    Description
-------------| -------------- | ---------------
findHololensUser() | None | Locates the activeHololens user 
Rpc/Cmd SyncAllVarsWithClient | varSS : Spawn Speed, varDS : Destroy Speed, varSA : Destroy Amount : Synchronizes variables through network
Rpc/Cmd SyncTaskType | task: The task type | Synchronizes task type over to client
Update() | None | Searchers until the Hololens user is located, once the Hololens user is found data is synchronized.