A graphical user-interface was created inspired by the user-friendly tilt-brush GUI. Each VR user has a toolbox clamped onto their non-preferred hand and can be enabled/disabled using the APPLICATION_MENU button. This toolbox acts as a GUI containing several buttons that enable different collaborative tools. The user can rotate the toolbox left or right by pressing the left/right side of the touchpad down. The collaborative features primarily consist of drawing, and block building tools. A virtual ray is casted off the users preferred-hand (ray-casting) and is used to interact with the GUI.

**Diagram: Toolpicker GUI**

![](https://gyazo.com/d50f820f6c8a4d4c68579b68ac250e55.png)

Class: ToolPicker: This class contains the core functionality of the ToolPicker.
Attached on Prefab ToolPicker -> Tools (A child of the SteamVR camera rig)

Parameter  |    Default    |    Description
-----------| ------------- | ---------------
Eraser | Eraser (Prefab) | A reference to the Eraser prefab
RootParent | VRMultiRigAttempt | The parent GameObject of the player
Cube/Cylinder/Sphere/Plane Prefab | Object prefabs | A reference to the spawnable object prefabs

Method       |   Parameters   |    Description
-------------| -------------- | ---------------
hoverTool() | Tool: The current tool that's being intersected by the virtual ray, trackedObj: A reference to the controller TrackedObject that the virtual ray is attached to, hitPoint: The exact position that the virtual ray is currently hitting. | This method performs a subtle animation increasing the size of the button temporarily when hovered, and also determines which tool is currently being hovered over. (Method is called from the FishingReel script)
disableTools() | TrackedObject: Ref to the controller with the laser | Disables all the tools. (Invoked when user disables the toolpicker)
resetRotation() | None | Resets the rotation animation of the ToolPicker. Invoked when toolpicker disabled
rotateToolPicker() | Controller, TrackedObject | Allows the user to rotate the toolpicker
CmdCreateObject() | hitPoint: The current hit point position of the virtual ray, obj = The gameobject prefab that's going to be spawned | Spawns a new object and synchronizes over network
selectTool() | tool: The tool that's being hovered, trackedObj: the parent controller of the virtual ray, hitpoint: The hitpoint position of the virtual ray | Selects the tool that the user picks