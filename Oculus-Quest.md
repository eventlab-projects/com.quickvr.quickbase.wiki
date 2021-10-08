# Prerequisites
* You need to install [Android Build Support](https://docs.unity3d.com/Manual/android-sdksetup.html) on your Unity Editor. 
* You need an Oculus Developer account and activate the developer mode of Oculus Quest. Follow the steps [here](https://developer.oculus.com/documentation/native/android/mobile-device-setup/). You don’t need to install the Oculus ADB drivers, as they are automatically installed by Unity on the previous step. 

# Project Setup

Go to _File > Build Settings_ and switch to _Android_ platform. Wait till the process is finished and the assets are reimported. 

[[img/00_HelloWorld/00_ProjectSetup/01.png]]

Go to _Edit > Project Settings > XR Plugin Management_. Select _Oculus_ to install the specific package on the _Android_ tab. 

[[img/00_HelloWorld/00_ProjectSetup/03.png]]

Do the same on the _Desktop_ tab if you pretend to use the _Oculus Link_ feature to test your projects in the _Editor_ before doing the build. 

[[img/00_HelloWorld/00_ProjectSetup/04.png]]

Now go to _Edit > Project Settings > Player_ and set _Minimum API level_ to 23. 

[[img/00_HelloWorld/00_ProjectSetup/05.png]]