The VR user has some different interaction tools to allow users to collaborate together in a virtual environment. Features primarily consist of drawing, and block building tools. A virtual-ray (raycasting) is casted off the users preferred-hand and is used to interact with objects.

# Drawing Tools
Class: **paintbrush**,  **Pencil**,  **splashTool**: These classes handle the functionality of different drawing styles

Parameter  |    Default    |    Description
-----------| ------------- | ---------------
Texture | TexturePrefab | Stores a reference to the texture prefab
DrawParent | DrawParent (Transform) | The texture is set as a child of the draw parent
drawing | false | Checks whether the user is currently drawing or not
drawingCounter | 0 | Keeps track of the amount of textures spawned

Method       |   Parameters   |    Description
-------------| -------------- | ---------------
CmdChangeVisibility() | enabled (bool) | Tells the server that this tool is currently enabled and active
AssignParent() | None | Instantiates a new parent and assigns the texture prefab as a child of the parent
CmdCreateTexture() | position: The position where the texture spawns, eulerAngles: The angle where the texture spawns | Spawns a new texture and synchronizes it to the server

# Block-building Tools
Class: **ToolPicker**: These classes handle the functionality of different object spawning

Parameter  |    Default    |    Description
-----------| ------------- | ---------------
cubePrefab/CylinderPrefab/spherePrefab/planePrefab | (prefab)| Stores a reference to the object prefab

Method       |   Parameters   |    Description
-------------| -------------- | ---------------
createObject / CmdCreateObject() | hitPoint: The current hit point position of the virtual ray, obj = The gameobject prefab that's going to be spawned | Spawns a new object and synchronizes over network

**The Manipulation menu is comprised of 5 categories:**

**Return:** Where a user simply exits out of the manipulation menu and performs no manipulation.

**Movement:** Where the selected object will attach to the ray, and the user can move its position.

**Delete:** A selected object will be deleted from the scene.

**Colour Picker:** A 32bit colour picker will appear on the controller, and the user will be able to change the colour of an object.

**Scale Option:** Using the HTC Vive touchpad or Oculus Rift joystick, a user will be able to increase or decrease the size of the selected object.

[Click here to see the GUI documentation](https://github.com/kieran196/C2_Collaboration_V1/wiki/GUI/_edit)