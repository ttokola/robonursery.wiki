AgentParser is a tool used for building functioning robots from 3D models and moving them according to AI’s inputs. AgentParser folder contains AgentParser.cs and AgentProto.cs. AgentProto is an example file of a class that inherits the AgentParser class. AgentParser contains several virtual functions that can be overridden in AgentProto and is intended to be used by creating an inheriting class such as AgentProto.
How to use
Drag and drop “AgentProto.cs” to the desired GameObject. 
Initialize the script by clicking the context menu (top right corner of the script window) and press “Initialize AgentProto”. After this a view similar to picture below should appear.
Configure the components. 
Execute desired functionalities with the “Run” flag or from context menu.
Limitations and notes:
* In order for movement to work, make sure that ML-Agents environment is imported and working in your Unity environment. Also make sure that the “MoveMovableParts(float act[])” function is called in the AgentStep() function of your agent file.
*  In order for robot building to fully work the 3D model must be in similar format as seen in picture below. There must be a main GameObject that is the parent for rest of the GameObjects. Below should be a single child that corresponds to a part of the robot. All the parts that are directly connected to this GameObject should be its children. All the GameObjects that are directly connected to these objects should be their children etc. There can be GameObjects that don’t directly correspond to any actual part of the robot in between these object(see “Wheels” in the picture).
![](https://github.com/ttokola/robonursery/blob/master/Assets/img/Ruttunen.JPG)
* When the script is executed from the context menu all the changes the script makes are permanent and if you make a mistake you must remove undesired colliders etc. by hand. 
When it is executed with the run flag on any changes you make to the robot during play are not saved and will be forgotten when execution ends  
* Utilize override functions in AgentProto to fine tune and automate robot building! AgentParser is intended to help you to build all kinds of robots so if your robot differs significantly from Ruttunen’s design you need to do some tweaks with the override functions.
* Adding new features is encouraged!
