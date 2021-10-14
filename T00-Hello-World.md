This tutorial presents a very simple application to test that the project has been set up correctly and the library is working. 

# Scene Setup

Create a new empty scene. Drag & drop one of the default characters provided with the library. You can find them at _Packages > QuickVR.QuickBase > Runtime > Avatars > 3DCharacterDummy > Models_. Choose either the _FemaleDummy_ or the _MaleDummy_. They are humanoid characters properly configured to work with QuickVR. 

[[img/00_HelloWorld/01_SceneSetup/00.png]]

If you want to use your own character, you just need to be sure that it is rigged as a Humanoid. 

[[img/00_HelloWorld/01_SceneSetup/01.png]]

Back into your scene hierarchy, select the character and add the _QuickUnityVR_ component. Set the Hand Tracking Mode to _Controllers_. 

[[img/00_HelloWorld/01_SceneSetup/02.png]]

Drag and drop the prefab _pf_Mirror_ into the scene. 

[[img/00_HelloWorld/01_SceneSetup/03.png]]

If you are working with _Unity 2019_ there is one step left. You have to add a new _GameObject_ in your scene and add the component _QuickVRManager_ to it. You'll see that many components are automatically added to this _GameObject_, but the important one is the first one, the _QuickVRManager_ component. You must change the _XR Mode_ field to _XR Plugin_. 

[[img/00_HelloWorld/01_SceneSetup/04.png]]

This will force _Unity 2019_ to run using the _XR Plugin_ setup. You can also configure your project to use _Legacy XR Settings_ but this is strongly inadvisable, as this legacy system has been discontinued and completelly removed from _Unity 2020_ onwards. 

# Run the Scene

If your device supports XR mode from the editor (e.g., _Oculus Link_, _HTC VIVE_...), you can now press play on the editor to start the scene. On the contrary, you have to build the application and upload it to your specific VR device. To do so, first go to _File > Build Settings_ and add the current scene. 

[[img/00_HelloWorld/02_RunTheScene/00.png]]

Make sure that your Oculus Quest is connected and detected by Unity. Check if you can see it in Run Device. The specific model and serial number depends on your own device. 

[[img/00_HelloWorld/02_RunTheScene/01.png]]

Select _Build and Run_. If your Oculus Quest does not appears on the Run Device list, make sure that the device is on and properly connected into your computer, either directly to the graphics card on the USB-C port (if any) or using a USB-C to USB-3 cable and connected to a USB-3 port on your computer. 
Once the application has started, press the _Y_ button on your left controller to calibrate. 

You’re done!
