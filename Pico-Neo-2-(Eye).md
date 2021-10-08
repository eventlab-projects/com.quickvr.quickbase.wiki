# Prerequisites
* You need to install [Android Build Support](https://docs.unity3d.com/Manual/android-sdksetup.html) on your Unity Editor. 

# Project Setup
Go to _File > Build Settings_ and switch to _Android_ platform. Wait till the process is finished and the assets are reimported. 

[[img/00_HelloWorld/00_ProjectSetup/01.png]]

Download the corresponding SDK from [Pico's website](https://developer.pico-interactive.com/sdk/index?id=8). You must download the _Unity XR Platform SDK_, __not__ the _PicoVR Unity SDK_. 

[[img/EyeTracking/00.png]]

Extract the contents of the downloaded file to a local folder on your disk. Now open _Unity_ and go to _Window > Package Manager_ and click on the _‘+’_ symbol in the top left corner of the new window. Select _Add package from disk…_

[[img/EyeTracking/01.png]]

Navigate to the local folder where you decompressed the package and open the _package.json_ file. Wait till the install process is finished. 

[[img/EyeTracking/02.png]]

Now go to _Edit > Project Settings > XR Plug-in Management_ and in _Android Settings_ select _PicoXR_. Make sure that the _Initialize XR on Startup_ option is checked (it is by default). 

[[img/00_HelloWorld/00_ProjectSetup/04.png]]

Now go to _Edit > Project Settings > Player_ and set _Minimum API level_ to 26. 

[[img/00_HelloWorld/00_ProjectSetup/05.png]]

__IMPORTANT__ your scene must contain a _GameObject_ with the component _PXR_Manager_ on it. Otherwise you may experience that the frame rate is locked at 30FPS. 