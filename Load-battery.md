Related script: [LoadBattery.cs](../blob/master/Assets/Scripts/Bot/Routines/LoadBattery.cs)

This routine will cause the robot to move towards docking station, if the battery charge is not full, and load until fully charged.

Additional logic is required in sequences to automatically load on low charge (e.g. halt sequence on low charge and begin executing this routine).

No other routine or control function should be called while executing this routine.

Example of loading battery:
```csharp
public class MyScript : MonoBehaviour
{
    // Drag the movement controls onto the script through the inspector
    public LoadBattery loadBatteryRoutine;

    void FixedUpdate ()
    {
        loadBatteryRoutine.Execute();
    }
}
```

The routine should be continuously called on each FixedUpdate().

Refer to the related script for full listing of the functions of this routine, and their usage.