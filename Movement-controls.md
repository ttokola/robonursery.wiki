Related script: [MovementControls.cs](../blob/master/Assets/Scripts/Bot/MovementControls.cs)

Movement controls are the basic controls used to move the robot around the environment. The bot can be driven towards a coordinate, or turned towards a coordinate. A coordinate can be a plain Vector3 containing the x and z coordinates (y is ignored). A coordinate can also be given in the form of transform. In this case, the coordinate is inferred from the location of the transform.

Pathfinding can also be used with movement - check the script file for usage.

Example of driving towards the position x=5, y=0 (ignored), z=6:
```csharp
public class MyScript : MonoBehaviour
{
    // Drag the movement controls onto the script through the inspector
    public MovementControls movementControls;

    void FixedUpdate ()
    {
        movementControls.DriveTo(new Vector3(5, 0, 6));
    }
}
```

Movement is incremental - it has to be called continuously in each FixedUpdate.

Refer to the related script for full listing of movement functions and their usage.