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
public static float GetBlinkFactorEyeRight();
```
```C#
public static bool IsEyeLeftTracked();
```
```C#
public static bool IsEyeRightTracked();
```
```C#
public static bool IsEyeCombinedTracked();
```