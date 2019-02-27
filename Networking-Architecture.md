## Networking Architecture

Our networking system we use in this project is a server/client architecture using the default Unity Networking system UNet. Documentation regarding Unity Networking attributes and UNet calls used in this project can be found on the official [UNet Documentation Page](https://docs.unity3d.com/Manual/UNet.html). In our architecture, a local-server is setup at run-time where a player can either connect as a host or client.

## Player Architecture
Once a player has been connected as the server-host or client the player is assigned a unique player prefab identity which consists of five key child CameraRigs:

1. A VR Simulator: This is using VRTK and simulates a VR device without requiring a HMD. This is most useful for testing, however it is strongly recommended to connect to the SteamVR rig instead.

2. SteamVR Rig: The default SteamVR camera rig for the HTC Vive & Oculus Rift. The SteamVR version I'm using is a slightly older version. (before they updated their input-system)

3. An AR Rig: This is the rig automatically assigned to the AR user on start up. The AR Rig uses HoloToolKit and includes spatial mapping, input gestures, and an AR simulator (If not connected to the Hololens through Remote Holographic Player).

4. An Operator: This allows a remote user to connect as an operator on a PC. (However, it hasn't been tested too well as I focused more-so on VR/AR collab rather than including PC.

5. An Opti-Track Rig: Currently, this isn't used in the project but this rig is used to communicate with the Opti-Track motif server. It could be interesting to replace inverse kinematics/3pt tracking with a full-body Opti-Track suit.

