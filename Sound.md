A Unity scene can have one active Audio Listener component. The active Audio Listener is currently in Movable Camera.

The bots have audio sources in the following components:
###Body  
* Low Charge. Played once by the Battery script when the battery depletes to a designated charge.
* Empty Battery. Played once by the Battery script when the battery is completely drained.
* Full Charge. Played once by the Battery script when the battery is filled to maximum charge.

###LWheelHitBox
* Engine Sound. Played continuously by the WheelRotator script when the left wheel is being used.

###RWheelHitBox
* Engine Sound. Played continuously by the WheelRotator script when the right wheel is being used.