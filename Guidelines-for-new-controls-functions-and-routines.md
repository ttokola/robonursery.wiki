First, see [[Robot control]] for recommended return code usage.

Any control functions should be implemented as much as possible through the Unity physics engine, using rigidbodies. Be careful if direct control of transforms is required, as this can easily cause problems and bugs in the physics simulation.

Routines should use the control functions as much as possible to provide an interface for more specified and complex actions. Current routines are mostly implemented with a state machine.