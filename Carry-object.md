TODO: Add referred script

CarryObject script performs next action:
1. Approach object
2. Extend arms to grab object
3. Pick up object
4. Carry object to another location
5. Drop object

CarryObject script must be attached to nannybot or lilbot game object.

Script can be started calling setTask-function. 

CarryObject script disables colliders and gravity of the carried object during the carrying action.

Example of starting routine:
```csharp
public class exampleScript : MonoBehaviour {
    public GameObject targetobj;
    public Transform targettransform;
    public GameObject nannybot;

    void Test () {
        CarryObject co = nannybot.GetComponent<CarryObject>();
        co.setTask(targetobj, targettransform, 0.0f, new Vector3(0,-1, 0));
    }
}
```