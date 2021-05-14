_QuickVR_ supports _Eye Tracking_ for the device _Pico Neo 2 Eye_. To get this feature, first of all you need to download the corresponding SDK from [Pico's website](https://developer.pico-interactive.com/sdk/index?id=8). You must download the _Unity XR Platform SDK_, __not__ the _PicoVR Unity SDK_. 

[[img/EyeTracking/00.png]]

Extract the contents of the downloaded file to a local folder on your disk. Now open _Unity_ and go to _Window > Package Manager_ and click on the _‘+’_ symbol in the top left corner of the new window. Select _Add package from disk…_

[[img/EyeTracking/01.png]]

Navigate to the local folder where you decompressed the package and open the _package.json_ file. Wait till the install process is finished. 

[[img/EyeTracking/02.png]]

Now go to _Edit > Project Settings > XR Plug-in Management_ and in _Android Settings_ select _PicoXR_. Make sure that the _Initialize XR on Startup_ option is checked (it is by default). 

[[img/EyeTracking/03.png]]

Create a new sample scene by adding a properly rigged Humanoid character and make sure that it has the bones defined for the eyes. Add the component _QuickUnityVR_ to this character. Also add a mirror in front of the character to properly see the eye tracking. 

[[img/EyeTracking/04.png]]

Now go to _File > Build Settings_. Make sure that your _Pico Neo 2 Eye_ is connected to the computer using a USB-C cable and that it appears on the _Run Device_ list. Now just click on _Build and Run_ and wait the process to finish. 

[[img/EyeTracking/05.png]]

Put on the HMD and once the application starts, press the _Y_ button in order to calibrate. You can check on the mirror that the eyes are moved in the direction you are looking at. 

[[img/EyeTracking/06.png]]

# Blinking

A part from eye direction, we can also track when the user is blinking and map it to our virtual avatar. In order to do so, it is __mandatory__ that our character has the blinking blendshapes defined for the left and the right eye individually. Supposing it is true, select the character in the hierarchy, and in the _QuickUnityVR_ component, go to the _Face Controls_. For the _Left Eye_, open the _Blinking_ section and use the _Add_ button to define all the _SkinnedMeshRenderers_ that are affected by the _blinking_ blendshape, and for each of them, you must define the _BlendShapde ID_ using the popup menu. Repeat this process for the _Right Eye_. 

[[img/EyeTracking/07.png]]

Build and run the application again, and now you should be able to syncrhonize the blinking of the virtual character with your own blinking. 

[[img/EyeTracking/08.png]]



