In this tutorial we will see a practical use case for the _[[InputManager]]_. We will move our character through the scene by using different input systems. Start by adding a new _GameObject_ to your scene and add the _InputManager_ component to it. 

[[img/02_InputManager/00.png]]

If you expand this _GameObject_ you'll see the default implementations that are automatically created. If you select any of this implementation, you can see and modify the mapping of each of the virtual axis/button. 

[[img/02_InputManager/01.png]]

Now create a new _C# script_ and implement a very simple _CharacterController_ like the following:

[[img/02_InputManager/01a.png]]

Add this script to your character. Now if you press _Play_ you'll see that you are able to move the character using any defined input: Keyboard, Mouse, Gamepad or VR Controllers. But the key aspect here is that the code that we have done is accessing to those values using a single call to _InputManager.GetAxis(...)_, we don't need to call each specific implementation to account for different input types. 

[[img/02_InputManager/01b.png]]

Notice also that we are trying to retrieve the value of a button called _ToggleMove_ to enable/disable the movement on runtime. So in order to make it work, we need to create a new virtual button with that name. Select the _GameObject_ containing the _InputManager_ component and add a new button by clicking on _Add New_ in the _Virtual Buttons_ section. Name it _ToggleMove_. 

[[img/02_InputManager/01c.png]]

Configure the mapping of this newly created button for each _InputManager_ implementation as you wish. Now you can enable and disable the movement by accessing to this virtual button. 

# Creating a new InputManager implementation

Imagine that you want to move throught the scene using your body, so if you lean forward/backwards you move forward/backwards and if you lean right/left you rotate right/left. Start by creating a new _C# script_, name it _InputManagerBodyPose_ and make it inherit from _[[BaseInputManager]]_. You must provide an implementation for _ImpGetAxis_ and _ImpGetButton_ methods. So to start, simply provide a dummy implementation:

[[img/02_InputManager/02.png]]

We are going to need a reference to the [_Animator_](https://docs.unity3d.com/ScriptReference/Animator.html) from which we will compute the body pose. We will also need two more class attributes, a _deadLeanAngle_ that will indicate from what lean angle we start accounting for, and _maxLeanAngle_ that as its name indicates, defines the maximum lean angle. 

[[img/02_InputManager/03.png]]

Next we need to provide a list with the names of the concrete axes of this implementation. The easiest way to do so is to create an _enum_ with the names of the axes and then override the _GetAxisCodes_ function like this:

[[img/02_InputManager/04.png]]

The generic function _GetCodes_ creates for you an array of strings that contains the names of the elements of the given _enum_ type. Now let's provide a real implementation for _ImpGetAxis_. 

[[img/02_InputManager/05.png]]

I won't enter in the details of the implementation here because is quite straight forward. In general lines, if the input axis is _LeanForward_, we are computing the forward lean angle of the body with respect to the up vector, and if the input axis is _LeanSide_, we are computing the side lean angle. The basic idea here is that you must provide a specific implementation for each of the possible axes that you have defined. 

Now back on the hierarchy of your scene, create a new _GameObject_ that will be a child of the _QuickVR.InputManager GameObject_. Attach the _InputManagerBodyPose_ component to it and define the mapping for the _Horizontal_ and _Vertical_ axes.

[[img/02_InputManager/06.png]]

Press _Play_ to effectively see that you can move by using your body. Here as we are in first person, it is useful to set a floor with some kind of chess board pattern to better realize that we are moving. 

Now let's define a button for this implementation. Following the same procedure than before, create an _enum_ that will contain the list of the names of the buttons and then override the function _GetButtonCodes_ as follows:

[[img/02_InputManager/07.png]]

And provide a real implementation for _ImpGetButton_:

[[img/02_InputManager/08.png]]

Again I am not giving implementation details here as it is basic geometric computations and it is not the purpose of this tutorial, but the main idea is that we are checking if the arms are in _TPose_ by computing the angles with the up and forward vectors of our animator. 

Back to the scene hierarchy, go to the _InputManagerBodyPose_ and map the virtual button _ToggleMove_ to _TPose_. Now if you press play, you can toggle the movement on and off by setting your upper body in _TPose_. You can tweak the attribute _tPoseThresholdAngle_ to adjust when you consider the arms are in _TPose_. 

[[img/02_InputManager/09.png]]

Congratulations! You've learned how to use the _InputManager_ and also you've seen how to provide a new implementation for your custom input types. As an exercise, you can try to add more axes and buttons to the _InputManagerBodyPose_. 


