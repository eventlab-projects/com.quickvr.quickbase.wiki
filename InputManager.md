The _InputManager_ of _QuickVR_ offers a common interface to manage any kind of input. So it accounts for traditional input like keyboard, mouse, and gamepads. It also handles any VR controller natively supported by _Unity_ like the _VIVE_ or the _Oculus_ controllers. But you can also create your own _InputManagers_ by inheriting form _BaseInputManager, to account for a custom type of input like hand gestures, voice commands, body poses or in short, anything that can be translated to an input. 

The _InputManager_ defines a set of _Virtual Axes_ and _Virtual Buttons_. A _Virtual Axis_ is an input type that returns a value in the range __[-1..1]__; A _Virtual Button_ is an input type that has three possible states: 
* __Triggered__: Returns true the first frame that the button is pressed.
* __Pressed__: Returns true during all the frames that the button is pressed. 
* __Released__: Returns true the first frame that we stop pressing the button. 

The following implementations are already included with _QuickVR_:
* [[BaseInputManager]]
* [[InputManagerKeyboard]]
* [[InputManagerMouse]]
* [[InputManagerGamepad]]
* [[InputManagerVR]]




