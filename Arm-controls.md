Related script: [ArmControls.cs](../blob/master/Assets/Scripts/Bot/ArmControls.cs)

Arm controls are used to move the arms towards a given angle. A ball joint is used to move each part of the arm - and for each ball joint, horizontal and vertical angles can be set. Implementation of the BallJoint is found in [BallJoint.cs](../blob/master/Assets/Scripts/Bot/BallJoint.cs), but understanding it is not necessary for arm control.

Currently, arms can be only moved towards a static angle, but you can sequence multiple arm movements to achieve expressions such as waving.

You can also add shorthands for commonly used angles to avoid using long function calls with many magic numbers, see the main script for instructions.

Example of setting the arm angles upwards (shorthand position)
```csharp
public class MyScript : MonoBehaviour
{
    // Drag the movement controls onto the script through the inspector
    public ArmControls armControls;

    void FixedUpdate ()
    {
        armControls.SetStaticPosition("up");
    }
}
```

As with movement, arm control is incremental - it has to be called continuously in each FixedUpdate.

Refer to the related script for full listing of arm control functions and their usage.