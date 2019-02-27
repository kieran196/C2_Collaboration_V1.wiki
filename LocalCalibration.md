For the user-study I've implemented a relatively basic system to calibrate the Hololens and Vive to have one colocalized space. In order to do this a pre-calibration step is performed at startup where the Hololens user aligns a Vive Controller with an AR displayed 'ghost' Vive controller ([see the tutorial I created for more information about how to set it up](https://github.com/kieran196/C2_Collaboration_V1/wiki/User-study-setup)).

One of the good things about this system is no additional tracking (Vuforia) or Vive Trackers are required to achieve this calibration. Basically how it works is an offset is calculated between the Hololens coordinate space and Vive coordinate space and using this offset we can successfully calibrate Vive Tracked Objects onto the Hololens.

The equation to achieve this calibration is as followed:
Offset (OS) is calculated where:rwV(x1, y1, z1) = The real-world Vive Controller position, and
arG(x2, y2, z2) = The position of the Augmented ghost Vive Controller.

**OS(x3, y3, z3) = (-x1 - x2, y1 - y2, -x3 - y3)**

The offset is then applied onto the Vive TrackedObjects and called once per frame.
Where HP = Calibrated head position, and oHP(x4, y4, z4) = Origin head position:

**HP = (-x4 - x3, y4 - y3, z4 - z3)**

Class: syncTransformData: This class provides the Hololens with the positions and rotations of the controllers and Vive HMD. The original Vectors are being read from the Hololens each frame and is used to calibrate the Vive coordinate system on the Hololens. 


Parameter  |    Default    |    Description
-----------| ------------- | ---------------
IsVive| VR (True), AR (False)| Tells the script whether it's currently running a Vive or Hololens
VivePressed | false | Determines whether the Vive (VR user) controller was pressed
ViveARPressed | false | Determines whether the Vive (AR user) controller was pressed
Cmd/Rpc SyncControllerPress() | Empty | Synchronizes the VivePressed/ViveARPressed with the Hololens. client)
Position/Rotation | Vector3.zero | The vive position/rotation of HMD and controllers.
Cmd/Rpc SyncData | Empty | Synchronizes the vive position/rotation of HMD and controllers with Hololens. (client) 
WrapAngles() | Empty | Wraps the angles of the HMD/Controllers to get the correct eulerAngles.

Class: calibrationManager: