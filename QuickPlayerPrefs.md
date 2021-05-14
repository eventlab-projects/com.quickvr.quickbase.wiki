_Unity_ offers a powerful tool called [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) that is very useful to store variables that must remain between different executions of the same application. It is mainly used to configure some aspects of the application in runtime, avoiding having multiple builds with specific configurations. 

However there are two important limitations in our case. First, _Unity_ does not provide an easy way to manage and edit the variables already defined. The _PlayerPrefs_ are stored locally in the device (the specific location depends on each platform), but we don't have any clue on what variables we've already created and we have to manually look for them and delete them through code. Second, as those variables are stored locally on the device, we cannot keep the configuration of our application from device to device. So a very common use case here is that we configure our application in some way (we define the language, the experiment condition,...) and we want to keep that configuration when moving that instance of the application to another device. 

To open the _PlayerPrefs_ window, go to the top menu and select _QuickVR > PlayerPrefs_. You can drag the window and set it in any desired part of your layout. 

[[img/QuickPlayerPrefs/00.png]]

You can create any setting of type __string__, __int__, __float__, __bool__ and __Enum__. 


