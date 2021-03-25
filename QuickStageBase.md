This is the base class of any _QuickStage_. Any new stage that we create must be a subclass of _QuickStageBase_, or another stage that at some point inherits from _QuickStageBase_. 

There are 3 main functions that we have to take into consideration when creating a new _QuickStage_:

* __Init__: This function is called when the stage starts its execution. You want to set here any logic that is executed one time, when the stage starts. 
* __CoUpdate__: This is the main [coroutine](https://docs.unity3d.com/Manual/Coroutines.html) that you want to override and here is where you usually want to set the logic of this specific stage. When _CoUpdate_ ends, the next function _Finish_ is automatically called. As _QuickStageBase_ inherits from _MonoBehaviour_, you can also control the logic of the stage in the _Update_, _LateUpdate_, _FixedUpdate_…But in this case, you are responsible of calling the function _Finish_ when the logic of this stage is over, otherwise the control flow will remain on this stage. 
* __Finish__: This function is called when the stage finishes. This process is automatically done when CoUpdate ends, or called manually as explained previously. It basically ends the current stage and passes the flow control to the next stage in the hierarchy. 

A _QuickStageBase_ (and therefore, any _QuickStage_) exposes the following attributes:

* __Max Time Out__: If this value is set to something > 0, the stage will automatically end after __Max Time Out__ seconds. If you set its value to -1, the execution flow will remain on this stage and it will never end unless you manually call the _Finish_ method. You usually don't want this, but it is useful in some circumstances for example when debugging or when you intentionally want to keep the execution flow here for any reason. 
* __Press Key To Finish__: If this attribute is set to true, the stage won't finish until the user presses the _InputManager.DEFAULT_BUTTON_CONTINUE_. 

Some times an stage requires some instructions for the user describing what he has to do. The following attributes controls this:

* __Instructions Spanish__: The list of audio instructions to be played when the stage begins if the _PlayerPref Language_ has been set to SPANISH.
* __Instructions English__: The list of audio instructions to be played when the stage begins if the _PlayerPref Language_ has been set to ENGLISH. 
* __Instructions Audio Source__: Use this attribute to define a custom [_AudioSource_](https://docs.unity3d.com/ScriptReference/AudioSource.html)AudioSource to play the instructions. If you let it in blank, a default 2D _AudioSource_ will be used. This is useful for example, if you have another avatar in the scene with its own AudioSource that is giving the instructions to you. 
* __Instructions Volume__: The volume of the instructions when played. 
* __Instructions Time Pause__: The rest time from instruction to instruction. 



