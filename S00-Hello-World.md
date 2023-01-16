This tutorial presents a very simple application to test that the project has been set up correctly and the library is working. You can find the working example at __Packages > QuickVR.QuickBase > Runtime > Samples > 00_HelloWorld.__ 

# Scene Setup

Create a new empty scene. Drag & drop one of the default characters provided with the library. You can find them at __Packages > QuickVR.QuickBase > Runtime > Media > Avatars > 3DCharacterDummy > Models__. Choose either the __FemaleDummy__ or the __MaleDummy__. They are humanoid characters properly configured to work with QuickVR. 

[[img/Tutorials/t00/01_SceneSetup/00.png]]

If you want to use your own character, you just need to be sure that it is rigged as a Humanoid. 

[[img/Tutorials/t00/01_SceneSetup/01.png]]

Back into your scene hierarchy, select the character and add the __QuickUnityVR__ component. Set the __Hand Tracking Mode__ to __Controllers__. 

[[img/Tutorials/t00/01_SceneSetup/02.png]]

Drag and drop the prefab __pf_Mirror__ into the scene. 

[[img/Tutorials/t00/01_SceneSetup/03.png]]

If you are working with __Unity 2019__ there is one step left. You have to add a new __GameObject__ in your scene and add the component __QuickVRManager__ to it. You'll see that many components are automatically added to this __GameObject__, but the important one is the first one, the __QuickVRManager__ component. You must change the __XR Mode__ field to __XR Plugin__. 

[[img/Tutorials/t00/01_SceneSetup/04.png]]

This will force __Unity 2019__ to run using the __XR Plugin__ setup. You can also configure your project to use __Legacy XR Settings__ but this is strongly inadvisable, as this legacy system has been discontinued and completelly removed from __Unity 2020__ onwards. 

# Run the Scene

If your device supports XR mode from the editor (e.g., __Oculus Link__, __HTC VIVE__...), you can now press __Play__ on the Editor to start the scene. On the contrary, you have to build the application and upload it to your specific VR device. To do so, first go to __File > Build Settings__ and add the current scene by clicking on __Add Open Scenes__. Then click on __Build and Run__. The build process will start and if it succeeds, the application will be executed automatically on your target device. 

[[img/Tutorials/t00/02_RunTheScene/01.png]]

Once the application has started, press the calibration button (by default it is the __Y__ button on your left controller) to calibrate and see the the scene from the point of view of your avatar. 

You’re done!
