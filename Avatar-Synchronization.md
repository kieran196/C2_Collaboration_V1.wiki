Generating and handling of synchronization of Avatars over the Network is handled through the 'UserAvatarLoader' class. This class is attached as a GameObject to the root player parent. (VRMultiRigAttempt)

**Inspector Parameters**

Parameter  |    Default    |    Description
-----------| ------------- | ---------------
userAvatar | None | This stores a reference of the spawned avatar
SyncVarAvatar | None | This stores a networked reference of the spawned avatar
Avatar | None | This stores a reference to the avatar face prefab selected
AvatarID | None | This is the unique ID of the avatar face prefab selected
Head Parent | Camera | The avatar is attached as a child to Head Parent
Head Prefab | HeadPrefab | This is the networked prefab that is used to instantiate the avatar gameobject
Avatar Name | None | The name of the selected avatar

**Class Methods**

Method       |   Parameters   |    Description
-------------| -------------- | ---------------
Rpc/Cmd SpawnHead() | None | When called this method initializes the userAvatar and spawns a copy of HeadPrefab
CmdUpdateData() | None |  Calls the RpcinitializeHead() method.
RpcinitializeHead() | None | Updates the userAvatar gameObject, assigns the correct head mesh and material.
setupAvatar () | None | Finds a current active user avatar that hasn't been initialized and sets up the correct mesh/material etc. (This is used to initialize other users active avatars for a client connecting to the server)
Wait() | duration: The length of the delay (in s) | Sets the parent of the userAvatar to the camera head
Find() | objToFind: The object being searched for, gameObjects[]: The array of GameObjects we're searching through | Searches for a gameobject(avatar head) in the parameter array(array of all avatar heads).
FindInactiveObjectsByTag() | tag: The gameobject tag we're searching for. | Loops through all gameobjects (active or inactive) and searches for a gameobject with the assigned tag.
