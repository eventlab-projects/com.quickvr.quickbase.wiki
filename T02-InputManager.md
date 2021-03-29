In this tutorial we will see a practical use case for the _[[InputManager]]_. Start by adding a new _GameObject_ to your scene and add the _InputManager_ component to it. 

[[img/02_InputManager/00.png]]

If you expand this _GameObject_ you'll see the default implementations that are automatically created. If you select any of this implementation, you can see and modify the mapping of each of the virtual axis/button. 

[[img/02_InputManager/01.png]]

Now we are going to create a new _InputManager_ implementation. Imagine that you want to move throught the scene using your body, so if you lean forward/backwards you move forward/backwards and if you lean right/left you rotate right/left. Start by creating a new _C# script_, name it _InputManagerBodyPose_ and make it inherit from _InputManagerBase_. You must provide an implementation for _ImpGetAxis_ and _ImpGetButton_ methods. So to start, simply provide a dummy implementation:

[[img/02_InputManager/02.png]]

We are going to need a reference to the [_Animator_](https://docs.unity3d.com/ScriptReference/Animator.html) from which we will compute the body pose. We will also need two more class attributes, a _deadLeanAngle_ that will indicate from what lean angle we start accounting for, and _maxLeanAngle_ that as its name indicates, defines the maximum lean angle. 

[[img/02_InputManager/03.png]]


