This tutorial presents the most basic scene you can have to test that the project has been set up correctly and the library is working. You can find the working example at 

# Scene Setup

Open the scene that you will find at __Packages > QuickVR.QuickBase > Runtime > Samples > 00_HelloWorld.__ There you will find a __GameObject__ called __MaleDummy__, which is basically a generic humanoid avatar. It contains the __QuickUnityVR__ script on it. This is the main script you will use for body tracking. 

[[img/Tutorials/t00/01_SceneSetup/02.png]]

In order to use this script on your own avatar, you only need to ensure that the avatar has been rigged as a __Humanoid__. 

[[img/Tutorials/t00/01_SceneSetup/01.png]]

The scene contains another important __GameObject__ called __pf_Mirror__. This is a prefab that basically contains an script for producing planar reflections which works on any VR device. It is very useful on applications requiring embodiment, as it is demonstrated that seeing your virtual body moving syncrhonously with your movements greatly improves the __Body Ownership Illusion__ (BOI)__. 

[[img/Tutorials/t00/01_SceneSetup/03.png]]

If you are using __Unity 2020__ or later, you are ready to [Run the Scene](#Run the Scene). For __Unity 2019__, you will need an extra step. You have to add a new __GameObject__ in your scene and add the component __QuickVRManager__ to it. You'll see that many components are automatically added to this __GameObject__, but the important one is the first one, the __QuickVRManager__ component. You must change the __XR Mode__ field to __XR Plugin__. 

[[img/Tutorials/t00/01_SceneSetup/04.png]]

This will force __Unity 2019__ to run using the __XR Plugin__ setup. You can also configure your project to use __Legacy XR Settings__ but this is strongly inadvisable, as this legacy system has been discontinued and completelly removed from __Unity 2020__ onwards. 

# Run the Scene

If your device supports XR mode from the editor (e.g., __Oculus Link__, __HTC VIVE__...), you can now press __Play__ on the Editor to start the scene. On the contrary, you have to build the application and upload it to your specific VR device. To do so, first go to __File > Build Settings__ and add the current scene by clicking on __Add Open Scenes__. Then click on __Build and Run__. The build process will start and if it succeeds, the application will be executed automatically on your target device. 

[[img/Tutorials/t00/02_RunTheScene/01.png]]

Once the application has started, press the calibration button (by default it is the __Y__ button on your left controller) to calibrate and see the the scene from the point of view of your avatar. 

You’re done!
