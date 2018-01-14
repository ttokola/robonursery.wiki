AgentParser.cs contains all the functionalities of the AgentParser, excluding motor functions which are located within MovementControls.cs. 
Below some important functions within the AgentParser. See code comments for more details

`public void MoveMovableParts(float[] act)`, feeds values from float act[] to motors, intended to be used in Agent.AgentStep()

`public void ResetAgentPose(Vector3 position)` Resets the position and velocity of each GameObject in the agent to default values at Vector3 position location. Intended to be used in Agent.reset() when resetting the agent or environment for next step in training.

`public void ResetAgentPose()` Resets components and velocities to the starting values.
There are several virtual functions that are intended to be overridden in the inheriting class, check the code for examples.All virtual functions are located at the end of AgentParser.cs

`public virtual Component InitializationSettings(Component component)` Used for defining configurations in the AgentParser’s initialization in code instead of clicking with mouse in inspector.
	
Following virtual functions are intended for changing their respected components parameters. These functions are executed right after their respected component is added to the GameObject

`public virtual void ConfigurableJointSettings(Component component, ConfigurableJoint joint) `

`public virtual void HingeJointSettings(Component component, HingeJoint joint)` 

 `public virtual void RigidbodySettings(GameObject gameobject)`

 `public virtual void BoxColliderSettings(GameObject gameobject)`

`public virtual void MeshColliderSettings(GameObject gameobject)`

`public virtual void SphereColliderSettings(GameObject gameobject)`

`public virtual void CapsuleColliderSettings(GameObject gameobject)`

Following functions define how “Auto Set Action Indices” and “Auto Set Dimension” multipliers flags work.  

` public virtual void AddTorqueMultipliers(Component component)`

`public virtual int AddTorqueAction_Indices(Component component, int number)`

`public virtual void JointMultipliers(Component component)`

`public virtual int JointAction_Indices(Component component, int number)`
