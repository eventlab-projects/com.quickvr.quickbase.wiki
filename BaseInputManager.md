The _BaseInputManager_ is the base class of any _InputManager_ implementation. It is an abstract class and you must provide an implementation for the following methods:

```C#
//Returns the normalized value in the range [-1..1] of the specific axis for this implementation.
protected abstract float ImpGetAxis(string axis); 

//Returns __true__ when the specific _button_ of this implementation is pressed; __false__ otherwise. 
protected abstract bool ImpGetButton(string button); 
```

We also may want to define the names of the specific _axes_ and _buttons_ for this implementation. In order to do so you must overwrite the following methods:

```C#
//Returns the names of the axes of this implementation
public virtual string[] GetAxisCodes();

//Returns the names of the buttons of this implemenetation
public virtual string[] GetButtonCodes()
```

Check the [[T02 InputManager]] tutorial in order to see a complete example to create a new _InputManager_ implementation. 





