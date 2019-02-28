In order to handle the movement physics of the avatars we used [DeepMotions](https://www.deepmotion.com/avatar) inverse kinematics system during their closed-alpha program. Using this system, we were effectively able to simulate a full-body movement by tracking only 3 points (Left Controller, Right Controller, HMD). Although the avatar movement simulation won't mirror the exact users movement (eg as it's only predicting where the users legs are based on the hands & head movement) the system is still quite accurate. One of the limitations of our system is that although the avatar head simulates the actual users face/head, each user is generated with the same Avatar body. (One of their default robotic-bodies)

For more accurate body-tracking their are two potential solutions:
1. Attaching 2 additional vive trackers or OptiTracked objects to the users feet will considerably improve the Avatar prediction algorithms.
or
2. Using the Opti-Track settings set up in the project with a opti-track suit for full-body precise tracking.


In order to add additional trackers locate the BodyPrefab (VRMultiRigAttempt prefab > SteamVR > CameraRig > BodyPrefab). Then open up the child GameObject root and select humanoidController. Drag the tracked feet GameObjects into the Tnt Humanoid Controller foot target references.
![](https://i.gyazo.com/58d0ed1c232ae25e0881e1147edd157f.png)