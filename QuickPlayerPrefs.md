_Unity_ offers a powerful tool called [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) that is very useful to store variables that must remain between different executions of the same application. It is mainly used to configure some aspects of the application in runtime, avoiding having multiple builds with specific configurations. 

However there are two important limitations in our case. First, _Unity_ does not provide an easy way to manage and edit the variables already defined. The _PlayerPrefs_ are stored locally in the device (the specific location depends on each platform), but we don't have any clue on what variables we've already created and we have to manually look for them and delete them through code. Second, as those variables are stored locally on the device, we cannot keep the configuration of our application from device to device. So a very common use case here is that we configure our application in some way (we define the language, the experiment condition,...) and we want to keep that configuration when moving that instance of the application to another device. 

To open the _PlayerPrefs_ window, go to the top menu and select _QuickVR > PlayerPrefs_. You can drag the window and set it in any desired part of your layout. 

[[img/QuickPlayerPrefs/00.png]]

You can create any setting of type __String__, __Int__, __Float__, __Bool__ and __Enum__. In order to do so, use the __New Setting__ section. Set an identificative name in the _Key_ field. This name must be unique for each setting. Then select its type using the popup menu of the _Type_ field. For now, select any type but __Enum__, as this setting type requires some additional steps that will be explained later. When you're done, click on _Create New Setting_ and you will see that a new setting with the specified name and type appears on the _Custom Settings_ section. 

[[img/QuickPlayerPrefs/01.png]]

Create as many settings as you wish. Those settings are internally stored into an asset file. If you close your project and you open it again, the settings that you have created should remain. But to easily access from code, you need to do an additional step. Set a name of your choice in the _Custom Settings Script_ field and click on _Create Custom Settings Script_. 

[[img/QuickPlayerPrefs/02.png]]

This automatically generates a _C# Script_ stored in the _Assets_ folder, with the name you indicated in _Custom Settings Script_. If you open that script, you will see that there is a getter and setter function for each of defined settings with its corresponding type. So now in any of your scripts you can access those settings by simply calling those accessors. If we create new settings, we will need to create again the _Custom Settings Script_ in order to generate the getters and setters for the new settings. 

# Enums

If we want to create an __Enum__ setting, we must specify its type descriptor in the _Enum Type_ field. This depends on how the enum is defined. There are 4 possible cases:

1. If the enum is defined on the root of a _C# Script_, outside any class or namespace, the type descriptor is simply its name:
```C#
public enum AnEnum
{
    Value1, 
    Value2, 
    Value3,
    Value4,
}

//Enum Type: AnEnum
```

2. If the enum is defined __inside a namespace__, the type descriptor is _namespace.Enum Name_:
```C#
namespace ANameSpace
{
    public enum AnEnum
    {
        Value5,
        Value6,
        Value7,
        Value8,
    }
}

//Enum Type: ANameSpace.AnEnum
```

3. If the enum is defined __inside a class__, the type descriptor is _Class Name+Enum Name_:
```C#
public class AClass
{
    public enum AnEnum
    {
        Value9,
        Value10,
        Value11,
        Value12,
    }
}

//Enum Type: AClass+AnEnum
```

4. Finally if the enum is defined __inside a class inside a namespace__, the type descriptor is _namespace.Class Name+Enum Name_:
```C#
namespace ANameSpace
{
    public class AClass
    {
        public enum AnEnum
        {
            Value13,
            Value14,
            Value15,
            Value16,
        }
    }
}

//Enum Type: ANameSpace.AClass+AnEnum
```

The following example shows the result of creating a setting of _Enum_ type for each possible case. 

[[img/QuickPlayerPrefs/03.png]]
