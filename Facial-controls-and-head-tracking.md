Related scripts:  
[FaceControls.cs](../blob/master/Assets/Scripts/Bot/FaceControls.cs)  
[HeadTracking.cs](../blob/master/Assets/Scripts/Bot/HeadTracking.cs)

Face controls are used to change the mouth expression of the robot, and the angle of the eyebrows of the robot. The mouth expressions are implemented using textures, so additional textures have to be created for new expressions.

Eyebrow angles are changed simply by rotating the eyebrows around their z-axes.

Head can be tracked towards a transform by changing the target of the head tracking script. The maximum vertical and horizontal angle of the head can be limited via the public variables of the script, visible from the inspector.

Facial expressions and head tracking are permant, i.e. it is sufficient to call them once through Start() or FixedUpdate().

Example of changing expression and setting head tracking:
```csharp
public class MyScript : MonoBehaviour
{
    // Drag the facial controls and head tracking onto the script through the inspector
    public FaceControls faceControls;
    public HeadTracking headTracking;

    public Transform myTarget;

    void Start ()  // No need to call on each FixedUpdate()
    {
        faceControls.SetMouth("smiling");
        faceControls.SetEyebrowAngle("neutral");
        headTracking.target = myTarget;
    }
}
```

Refer to the related script for full function listing of facial controls, head tracking and their usage.