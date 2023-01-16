This tutorial presents a very simple application to test that the project has been set up correctly and the library is working. You can find the working example at __Packages > QuickVR.QuickBase > Runtime > Samples > 00_HelloWorld.__ 

# Scene Setup

Create a new empty scene. Drag & drop one of the default characters provided with the library. You can find them at _Packages > QuickVR.QuickBase > Runtime > Media > Avatars > 3DCharacterDummy > Models_. Choose either the _FemaleDummy_ or the _MaleDummy_. They are humanoid characters properly configured to work with QuickVR. 

[[img/Tutorials/t00/01_SceneSetup/00.png]]

If you want to use your own character, you just need to be sure that it is rigged as a Humanoid. 

[[img/Tutorials/t00/01_SceneSetup/01.png]]

Back into your scene hierarchy, select the character and add the _QuickUnityVR_ component. Set the Hand Tracking Mode to _Controllers_. 

[[img/Tutorials/t00/01_SceneSetup/02.png]]

Drag and drop the prefab _pf_Mirror_ into the scene. 

[[img/Tutorials/t00/01_SceneSetup/03.png]]

If you are working with _Unity 2019_ there is one step left. You have to add a new _GameObject_ in your scene and add the component _QuickVRManager_ to it. You'll see that many components are automatically added to this _GameObject_, but the important one is the first one, the _QuickVRManager_ component. You must change the _XR Mode_ field to _XR Plugin_. 

[[img/Tutorials/t00/01_SceneSetup/04.png]]

This will force _Unity 2019_ to run using the _XR Plugin_ setup. You can also configure your project to use _Legacy XR Settings_ but this is strongly inadvisable, as this legacy system has been discontinued and completelly removed from _Unity 2020_ onwards. 

# Run the Scene

If your device supports XR mode from the editor (e.g., _Oculus Link_, _HTC VIVE_...), you can now press play on the editor to start the scene. On the contrary, you have to build the application and upload it to your specific VR device. To do so, first go to _File > Build Settings_ and add the current scene by clicking on _Add Open Scenes_. Then click on _Build and Run_. The build process will start and, if the build process succeeds, the application will be executed automatically. 

[[img/Tutorials/t00/02_RunTheScene/01.png]]

Once the application has started, press the calibration button (by default it is the _Y_ button on your left controller) to calibrate and see the the scene from the point of view of your avatar. 

You’re done!
