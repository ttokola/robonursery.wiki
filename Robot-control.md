TODO: Explain how and why everything needs to called continuously in (Fixed)Update in Unity

At the lowest level, the robots can be controlled using primitive functions which control the wheels, arms, head and face of the robot. These functions are safe to be used simultaneously.

Additionally, more higher-level **routines (ADD LINK)** can be used to perform more complicated tasks. As the routines are implemented using the primitive functions, care must be taken not to use any primitive functions while calling a routine, as this can lead to race-conditions.

The return codes of primitive functions and routines (both referred to as **actions** for the duration of this section) should follow these basic guidelines:

* 0: Action completed successfully
* 1: Action in progress
* 2: Cannot execute action or action timed out
* 3+: Depends on action

Refer to function listing for more specific return code description.