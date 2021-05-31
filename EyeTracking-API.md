EyeTracking Data can be accessed using the static class _QuickEyeTracking_. This class automatically transforms the eye tracking data to the point of view of our target avatar, so it is advised to use this class, otherwise you'll have to transform the EyeTracking data yourself. 

So for example, to get the combined look direction in World Space of the left and the right eyes, we simply need to do:
```C#
QuickEyeTracking.GetDirectionEyeCombined();
```

Next there is the complete list of accessors in this class:

```C#
//Returns the direction of the Left Eye in World Space
public static Vector3 GetDirectionEyeLeft();
```
```C#
//Returns the direction of the Right Eye in World Space
public static Vector3 GetDirectionEyeRight();
```
```C#
//Returns the direction of the Combined Eye in World Space, 
//i.e., the midpoint inbetween Left and Right Eyes. 
public static Vector3 GetDirectionEyeCombined();
```
```C#
//Returns the blink factor of the Left Eye. 
//0.0 => Not blinking at all, eye completelly open. 
//1.0 => Totally blinking, eye completelly closed. 
public static float GetBlinkFactorEyeLeft();
```
```C#
//Returns the blink factor of the Right Eye. 
//0.0 => Not blinking at all, eye completelly open. 
//1.0 => Totally blinking, eye completelly closed. 
public static float GetBlinkFactorEyeRight();
```
```C#
//True => Left Eye is tracked; False otherwise.
public static bool IsEyeLeftTracked();
```
```C#
//True => Right Eye is tracked; False otherwise. 
public static bool IsEyeRightTracked();
```
```C#
//True => Combined Eye is tracked; False otherwise. 
public static bool IsEyeCombinedTracked();
```