Related script: [FallAndRise.cs](../blob/master/Assets/Scripts/Bot/Routines/FallAndRise.cs)

This routine will disable rotation locks from the bot, causing it to eventually fall down. It will then attempt to move back up using arms.

This routine might fail if the ball joint force parameters are tuned too low.

No other routine or control function should be called while executing this routine.

Example of falling and rising up forever:
```csharp
public class MyScript : MonoBehaviour
{
    // Drag the movement controls onto the script through the inspector
    public FallAndRise fallingAndCanGetUp;

    void FixedUpdate ()
    {
        fallingAndCanGetUp.Execute();
    }
}
```

The routine should be continuously called on each FixedUpdate().

Refer to the related script for full listing of the functions of this routine, and their usage.