This is the base class of any __QuickStage__. Any new stage that we create must be a subclass of __QuickStageBase__, or another stage that at some point inherits from __QuickStageBase__. 

There are three main functions that we have to take into consideration when creating a new __QuickStage__:

* __Init__: This function is called when the stage starts its execution. You want to set here any logic that is executed one time, when the stage starts. 
* __CoUpdate__: This is the main [coroutine](https://docs.unity3d.com/Manual/Coroutines.html) that you want to override and here is where you usually want to set the logic of this specific stage. When __CoUpdate__ ends, the next function __Finish__ is automatically called. As __QuickStageBase__ inherits from __MonoBehaviour__, it is possible also to control the logic of the stage in the __Update__, __LateUpdate__, __FixedUpdate__…But in this case, you are responsible of calling the function __Finish__ when the logic of this stage is over, otherwise the control flow will remain on this stage. 
* __Finish__: This function is called when the stage finishes. This process can be either executed automatically when __CoUpdate__ ends, or manually as explained on the previous point. It basically ends the current stage and passes the flow control to the next stage in the hierarchy. 

Any class inheriting from __QuickStageBase__ exposes the following attributes:

* __Max Time Out__: If this value is set to something > 0, the stage will automatically end after __Max Time Out__ seconds. If you set its value to -1, the execution flow will remain on this stage and it will never end unless you manually call the _Finish_ method. You usually don't want this, but it is useful in some circumstances for example when debugging or when you intentionally want to keep the execution flow here for any reason. 
* __Press Key To Finish__: If this attribute is set to true, the stage won't finish until the user presses the __InputManager.DEFAULT_BUTTON_CONTINUE__. 
* __Avoidable__: If this attribute is set to true, you can prematurely finish the execution of this stage by pressing the __InputManager.DEFAULT_BUTTON_CANCEL__. This is used mainly for debugging purposes. 

Sometimes a stage requires some instructions for the user describing what he has to do. The following attributes controls this:

* __Instructions Spanish__: The list of audio instructions to be played when the stage begins if the __PlayerPref Language__ has been set to __Spanish__.
* __Instructions English__: The list of audio instructions to be played when the stage begins if the __PlayerPref Language__ has been set to __English__. 
* __Instructions Audio Source__: Use this attribute to define a custom [AudioSource](https://docs.unity3d.com/ScriptReference/AudioSource.html) to play the instructions. This is useful for example, if you have another avatar in the scene with its own __AudioSource__ that is giving the instructions to you. If you let it in blank, a default 2D __AudioSource__ will be used.
* __Instructions Volume__: The volume of the instructions when played. 
* __Instructions Time Pause__: The rest time from instruction to instruction. 



