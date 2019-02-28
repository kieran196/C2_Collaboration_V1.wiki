**Five types of rigs are supported:**

1. **A VR Simulator:** Uses VRTK. Useful for testing VR, simulates a SteamVR camerarig without a HMD)

2. **SteamVR Camera Rig:** Supports HTC Vive & Oculus Rift HMDs

3. **AR Camera Rig:** Using Holo-toolkit, supports Hololens and other mixed reality HMDs

4. **Opti-Track Rig:** Communicates with Motif to track Opti-track objects. (Currently this isn't being used for anything in the system, but it can be used for full-body tracking or using controllers with the Hololens)

5. **Operator Rig:** Enables a PC operator that has access to a few different global monitoring tools.

Class: **cameraRigHandler:** The camera rig handler class is responsible for handling the functionality of users switching between rigs. SyncVars are used to synchronize data about the different types of rigs to the server/client.

Parameter  |    Default    |    Description
-----------| ------------- | ---------------
usingHololens | false | If set to true Hololens client will be automatically assigned the HololensRig
VR_Simulator/SteamVR/OptiTrack/AR Rig/OperatorPanel | Rig GameObjects | Stores a reference to each rig
CurrentRig | None | Stores the current active Rig.
RigType | Empty | A synchronized var that stores the current active rig.
LastRig | Empty | A synchronized var that stores the previous rig.
mainPanel | MainPanel GameObject | Stores a reference to the main menu panel (Where you assign your rig)
sidePanel | SidePanel GameObject | Stores a reference to the side panel (That's enabled when the application starts)
VRActivated | False | Checks whether VR has been enabled
CurrentState | MENU | Stores a reference of the current game state the user is in (MENU or GAME)

Method       |   Parameters   |    Description
-------------| -------------- | ---------------
GetRig() | None | Returns the CameraRig the user chooses (When inputting a key)
Rpc/Cmd LastRig() | None | Synchronizes the last Rig over network
AutoSwitchClientHololens() | None | Automatically sets up the Hololens client when usingHololens variable is enabled
SwitchClient() | None | While the user is in the menu sets up the CameraRig the user picks
OnStartLocalPlayer() | None | Assigns the local Operator Panel, and enables the Menus when the local user connects

