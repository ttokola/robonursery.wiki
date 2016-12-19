At the lowest level, the robots can be controlled using control functions which control the wheels, arms, head and face of the robot. These functions are safe to be used simultaneously.

Additionally, more higher-level [[routines]] can be used to perform more complicated tasks. As the routines are implemented using the control functions, care must be taken not to use any control functions while calling a routine, as this can lead to race conditions.

All scripts contain, in addition to method descriptions, a top-level comment further describing the functionality of the script.

Most custom scripts also contain tooltips for any public variables used by the script, usable by hovering the mouse over the public variable declaration in the inspector.

The return codes of control functions and routines (both referred to as **actions** for the duration of this section) should follow these basic guidelines:

* 0: Action completed successfully
* 1: Cannot execute action
* 2: Action in progress
* 3+: Depends on action

Refer to function listing for more specific return code description.