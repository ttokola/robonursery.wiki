*This page will very broadly describe robot action sequencing, see [sequence root directory](../blob/master/Assets/Scripts/Bot/SequenceExamples) for in-depth usage examples and template.*

Workflow of actually controlling the robots consists mainly of these phases:

1. Open the project, load the default scene (named versio0001 currently).
2. Duplicate the scene.
3. Import or remove any prefabs and assets into the scene.
4. If you are using prefab robots, check their scripts and parameters to be to your liking.
5. Create a new script for your sequence (or copy the template mentioned at the top of this page).
6. In your sequence script, declare any control functions, routines, and other public variables you need for your sequence, and drag the corresponding scripts and assets into the sequence script through the Unity inspector. You may also use GetComponent<foo> () etc. if you are comfortable with Unity. Robot interaction can be achieved for example by checking the statuses of the sequence scripts of other robots.
7. Sequence the required actions with any method you are comfortable with. Current sequence examples are implemented with a state machine.
8. Run the simulation.