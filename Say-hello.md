TODO: Add referred script

SayHello script performs next action:
1. Turn to target robot
2. Play voice message
3. Wave hand predefined number of times
4. Optionally trigger same script on target robot

SayHello script must be attached to nannybot or lilbot game object.

Script can be started calling setTask-function. 

Example of starting routine:
```csharp
public class exampleScript : MonoBehaviour {
    public GameObject lilbot;
    public GameObject nannybot;

    void Test () {
        SayHello sh = nannybot.GetComponent<SayHello>();
        sh.setTask(lilbot, 3, true);
    }
}
```