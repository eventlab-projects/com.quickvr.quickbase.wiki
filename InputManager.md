The _InputManager_ of _QuickVR_ offers a common interface to manage any kind of input. So it accounts for traditional input like keyboard, mouse, and gamepads. It also handles any VR controller natively supported by _Unity_ like the _VIVE_ or the _Oculus_ controllers. But you can also create your own _InputManagers_ by inheriting form _[[BaseInputManager]]_, to account for a custom type of input like hand gestures, voice commands, body poses or in short, anything that can be translated to an input. 

The _InputManager_ defines a set of _Virtual Axes_ and _Virtual Buttons_. A _Virtual Axis_ is an input type that returns a value in the range __[-1..1]__. Use the following function to get the value of a virtual axis, where _"virtualAxisName"_ is the name of the virtual axis:

```C#
InputManager.GetAxis("virtualAxisName");
```

A _Virtual Button_ is an input type that has three possible states: 
* __Triggered__: Returns true the first frame that the button is pressed. 
* __Pressed__: Returns true during all the frames that the button is pressed. 
* __Released__: Returns true the first frame that we stop pressing the button.

Use the following functions to get the state of a virtual button, where _"virtualButtonName"_ is the name of the virtual button:

```C#
InputManager.GetButtonDown("virtualButtonName"); //true => the button is Triggered; false otherwise. 
InputManager.GetButton("virtualButtonName");     //true => the button is Pressed; false otherwise. 
InputManager.GetButtonUp("virtualButtonName");   //true => the button is Released; false otherwise. 
``` 

You can get the value of a virtual axis by using _InputManager.GetAxis(virtualAxisName)_. To get the

There are some virtual axes and buttons already created by default:
* __Horizontal__: Represents the main horizontal _axis_. A common use is to manipulate the orientation of the character by rotating it left or right. You can use _InputManager.DEFAULT_AXIS_HORIZONTAL_ as a shortcut. 
* __Vertical__: Represents the main vertical _axis_. A common use is to manipulate the position of the character by translating it forward or backwards. You can use _InputManager.DEFAULT_AXIS_VERTICAL_ as a shortcut.
* __Continue__: Represents the main action _button_. A common use is to confirm a user action. You can use _InputManager.DEFAULT_BUTTON_CONTINUE_ as a shortcut.
* __Cancel__: Represents the secondary action _button_. A common use is to invalidate a user action. You can use _InputManager.DEFAULT_BUTTON_CANCEL_ as a shortcut.
* __Exit__: Used to close the application. You can use _InputManager.DEFAULT_BUTTON_EXIT_ as a shortcut. 
* __Calibrate__: Used to calibrate the participant on runtime. You can use _InputManager.DEFAULT_BUTTON_CALIBRATE_ as a shortcut. 

To create your own virtual axes and buttons, simply add a new _GameObject_ to your scene and add the _InputManager_ component to it. Use the _Add New_ and _Remove Last_ buttons to add/remove your own axes/buttons. 

[[img/02_InputManager/00a.png]]

Then you just need to map each virtual axis/button that you consider, to the specific axis/button of a concrete _InputManager_ implementation. The following implementations are already included with _QuickVR_:
* [[BaseInputManager]]
* [[InputManagerKeyboard]]
* [[InputManagerMouse]]
* [[InputManagerGamepad]]
* [[InputManagerVR]]