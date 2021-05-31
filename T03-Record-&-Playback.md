```C#
using UnityEngine;

using QuickVR;

public class TestCopyPose : MonoBehaviour
{

    protected QuickCopyPoseBase _copyPose = null;

    void Start()
    {
        _copyPose = gameObject.GetOrCreateComponent<QuickCopyPoseBase>();
        _copyPose.SetAnimatorSource(FindObjectOfType<QuickUnityVR>().GetComponent<Animator>());
        _copyPose.SetAnimatorDest(GetComponent<Animator>());
    }

    void Update()
    {
        _copyPose.CopyPose();
    }

}
```