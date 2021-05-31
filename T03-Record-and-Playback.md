Add a Humanoid avatar into the scene and name it _AvatarSource_. Add the _QuickUnityVR_ component on it. 

[[img/03_RecordAndPlayback/00.png]]

Add another Humanoid avatar into the scene and name it _AvatarTarget_. Set it in a visible position from _AvatarSource_. Add the component _QuickAnimationPlayer_ on it. 

[[img/03_RecordAndPlayback/01.png]]

Create a new _C# Script_ named _TestCopyPose_ as follows:

```C#
using UnityEngine;

using QuickVR;

public class TestCopyPose : MonoBehaviour
{

    protected QuickCopyPoseBase _copyPose = null;

    void Start()
    {
        //Get or create a QuickCopyBase component in this object. 
        _copyPose = gameObject.GetOrCreateComponent<QuickCopyPoseBase>();

        //The source animator is the one that has the QuickUnityVR component, as we 
        //are copying the avatar that has the tracking. 
        _copyPose.SetAnimatorSource(FindObjectOfType<QuickUnityVR>().GetComponent<Animator>());

        //The target avatar is this animator. 
        _copyPose.SetAnimatorDest(GetComponent<Animator>());
    }

    void Update()
    {
        //Update the copy pose
        _copyPose.CopyPose();
    }

}
```

Add the newly created script as a component of _AvatarTarget_. This will automatically add the _QuickCopyPoseBase_ on it and will configure this component in order to copy the pose from the avatar that currently has the tracking. If you press play now, you'll see that you are embodied in _AvatarSource_ and _AvatarTarget_ is copying your movements. Remember to recalibrate (by default pressing the _Y_ button on your controller) in order to start with the right orientation. 

[[img/03_RecordAndPlayback/02.png]]

Add a new _GameObject_ into the scene and add the _InputManager_ script on it. Create two new buttons named _Record_ and _Playback_ and define the corresponding mapping as you wish. Check the tutorial [[T02 InputManager]] for further information on this. 

[[img/03_RecordAndPlayback/03.png]]

Create a new _C# Script_ with the following content:

```C#
using UnityEngine;

using QuickVR;

public class TestAnimationPlayer : MonoBehaviour
{

    //The QuickAnimationPlayer component of the Avatar we want to record/playback. 
    public QuickAnimationPlayer _aPlayerAvatar = null;

    protected virtual void Update()
    {
        if (InputManager.GetButtonDown("Record"))
        {
            if (_aPlayerAvatar.IsRecording())
            {
                //If we are already recording, stop the current recording. 
                _aPlayerAvatar.StopRecording();
            }
            else
            {
                //Otherwise, start recording. 
                _aPlayerAvatar.Record();
            }
        }
        if (InputManager.GetButtonDown("Playback") && !_aPlayerAvatar.IsPlaying())
        {
            //Playback the previously recorded animation. 
            _aPlayerAvatar.Playback();
        }
    }

}
```
