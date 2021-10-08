# Prerequisites
* You need to install [Android Build Support](https://docs.unity3d.com/Manual/android-sdksetup.html) on your Unity Editor. 
* You need an Oculus Developer account and activate the developer mode of Oculus Quest. Follow the steps [here](https://developer.oculus.com/documentation/native/android/mobile-device-setup/). You don’t need to install the Oculus ADB drivers, as they are automatically installed by Unity on the previous step. 

# Project Setup
Use the Unity Hub to create a new empty project. 

[[img/00_HelloWorld/00_ProjectSetup/00.png]]

Unity will automatically create and load a new empty project. Once the project is loaded, Go to _File > Build Settings_ and switch to _Android_ platform. Wait till the process is finished and the assets are reimported. 

[[img/00_HelloWorld/00_ProjectSetup/01.png]]

Next we have to install the XR Plugin for Unity. Go to _Edit > Project Settings > XR Plugin Management_ and click on _Install XR Plugin Management_. 

[[img/00_HelloWorld/00_ProjectSetup/02.png]]

Once the base XR Plugin Management is installed, select _Oculus_ to install the specific package on the _Android_ tab. 

[[img/00_HelloWorld/00_ProjectSetup/03.png]]

Do the same on the _Desktop_ tab if you pretend to use the Oculus Link feature. 

[[img/00_HelloWorld/00_ProjectSetup/04.png]]

Now go to _Edit > Project Settings > Player_ and set _Minimum API level_ to 23. 

[[img/00_HelloWorld/00_ProjectSetup/05.png]]