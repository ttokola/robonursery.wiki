Related script: [PickupObject.cs](../blob/master/Assets/Scripts/Bot/Routines/PickupObject.cs)

This routine will cause the robot to move towards the target gameobject with rigidbody attached, attempt to pick it up, and then hold it until a command to drop the object is given.

Routine will only work reliably with simple objects with a rigidbody attached.

No other routine or control function should be called while executing this routine.

Example of picking object and dropping it, with a state machine:
```csharp
public class MyScript : MonoBehaviour
{
    // Drag the routine onto the script through the inspector
    public PickupObject pickupRoutine;

    public Gameobject targetWithRb;

    private int state = 0;

    void FixedUpdate ()
    {
        switch(state)
        {
        case 0:
            if (pickupRoutine.Execute(targetWithRb) == 0);
            {
                state = 1;
            }
            break;
        case 1:
            pickupRoutine.Drop();
            break;
        }
    }
}
```

The routine should be continuously called on each FixedUpdate().

Refer to the related script for full listing of the functions of this routine, and their usage.