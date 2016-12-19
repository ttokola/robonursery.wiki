Related script: [ArmControls.cs](../blob/master/Assets/Scripts/Bot/ArmControls.cs)

Arm controls are used to move the arms towards a given angle.

Example of driving towards the position x=5, y=0 (ignored), z=6:
```csharp
// Drag the movement controls onto the script through the inspector
public MovementControls movementControls;
movementControls.DriveTo(new Vector3(5, 0, 6));
```

Refer to the related script for full listing of movement functions and their usage.