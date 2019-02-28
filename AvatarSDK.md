In order to generate and display 3D avatar models we use the [Avatar SDK](https://avatarsdk.com/) Pipeline. Using the Avatar SDK facial recognition software users can upload a facial image and the system will generate a 3D model of their head. The avatar data is stored on a free cloud-server which can hold 50 avatars per month. The 3D head models are pulled from the online server allowing synchronization of avatars at run-time. The AvatarSDK also comes with a variety of basic facial feature animations such as: winking, smiling, mouth-movements etc. Ensure you're using the version of AvatarSDK in the repository because I've made modification with scripts to work with this networked project.

The scene 'AvatarGalleryCloud' is the initial scene that we start with, and after the user picks/creates their Avatar they are redirected using the GUI to the main project scene.

The full documentation of AvatarSDK can be found [here](https://docs.avatarsdk.com/unity-plugin/1.6.0/index.html)

**Uploading a facial image**
![](https://gyazo.com/0f28a9fe316abc7a17739e7d01329fbd.png)

**Generated 3D model**
![](https://gyazo.com/2d90567948971c62b8a2784a0ae2f679.png)
