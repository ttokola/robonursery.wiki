![](https://github.com/ttokola/robonursery/blob/master/Assets/img/proto.JPG)

**Config name**
When the “Export config” function is executed from the context menu the script generates a configuration file. This field determines the name of this file. 

**AddRelativeTorque/AddTorque multiplier**
When the script is executed with the Auto Set Dimension Multipliers flag these are the values that are set to each movable component’s active movement dimension multiplier. 

_**Flags:**_

**Run:** Script is executed during play. Changes the script makes are only active during play. Other way to execute the script is to execute it from the context menu. Then all the changes are done in inspector. Note that script never removes any of the additions it makes. If you add a parameter to a wrong component with the context menu executing you have to manually remove them.

**Add colliders:** Adds colliders to all objects that are set movable. Note that if you execute the script with Link flag on and attempt to link an object to another object that does not have a collider, the script will still add a collider to the connecting object with or without this flag 
 
**Link:** If object has a “Connect joint to” parameter other than “None”, The script connects that object to its chosen destination with its chosen joint type.

**Auto set Action_Indices**: Sets movable object’s action indices according to its dimension multipliers. Acton’s index start from zero and goes up until all parts are covered. Note that this does not check the system’s action size and can go higher than that. The system’s action size in ML-Agents brain should be set to match actsize manually. Actsize is updated in play mode and visible in the inspector.   

**Auto set Multipliers**: Set movable object’s dimension multipliers according to its action indices. It sets the value from “add torque modifier” or “add relative torque modifier” (depending on which motor is in use) to dimension multiplier field which corresponding action index value is zero or higher

**Note** When both “auto set Action_indices” and “auto set dimension multipliers” are active the script will set both action and dimension multipliers to preset values. These values can be changed by modifying AgentParser’s AddTorqueAction_Indices, AddTorqueMultipliers, JointMultipliers and JointAction_Indices functions. These functions are virtual se they can be modified in the inheriting class (AgentProto in our example).

_**Components**_

**Size:** Size of the component list. This values is not intended to be modified and is only visible due to the way Unity shows lists.

_**Elements:**_

**Part Name**: Name of the gameobject this component corresponds to

**Game Object:** Link to the GameObject

**Movable**: Sets the component movable. 

**Motor:** The way object is moved if it is set to movable

**Connect joint to:** When the AgentParser is executed with “Link” flag, this determines where the object will be connected to.

**Joint Type:** If ConnectJointTo is not “None” and script is executed with the “Link” flag this is the type of Unity joint that is used to connect the object to its destination
Collider: Type of collider that the script adds to this object if it is executed with the “Add Colliders” flag. Note that colliders are only added to objects that are movable or are being linked to something. Also during linking object to each other, both objects must have a collider. Script will set a collider to the destination object even if this variable is “None” or the “Add colliders” flag is not active.

**Dimension Multipliers and Action Indices:** These variables are in form of Vector3(X,Y,Z).The way AI’s inputs are received in the Unity is via a list of floats, more specifically float act[]. These values are linked to robot’s parts with the action indices variable. Values in action indices correspond to index in AI’s input list. Moving the objects is configured so that each of the AI’s inputs are made to correspond to a movement in certain dimension. When AI’s inputs are input to the motor function they are also multiplied by dimension multiplier value. This way user can give weights to different dimensions of movement. 
Concept is easier to understand with an example: By setting component’s action index values to Vector3(0, -1, 1) we set so that when the AI gives its input list, that list’s value act[0] is the force that we add to a component’s X-dimensional movement. With the same logic the component’s Z-dimensional movement is taken from list value act[1]. In this example Y-dimensional movement is not activated due to the value being less than zero and AI’s input list only containing positive indices. 
Before these values are given to the motor function they are multiplied with the value given in dimension multipliers vector. Action indice vectors X-component is multiplied by dimension multipliers vectors X-component etc.
