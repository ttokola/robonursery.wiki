TODO: Add referred script

ClapHands script performs next action:
1. Turn to target transform
2. Clap hands defined number of times

ClapHands script must be attached to nannybot or lilbot game object.



Script can be started calling setTask-function. In this function target transform and number of hand claps can be defined.

```csharp
public class exampleScript : MonoBehaviour {
    public GameObject nannybot;
    public Transform targettransform;
	void Test () {
		ClapHands ch = nannybot.GetComponent<ClapHands>();

                ch.setTask(targettransform, 5);
	}
}
```