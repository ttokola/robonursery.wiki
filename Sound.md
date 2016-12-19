A Unity scene can have one active Audio Listener component. The active Audio Listener is currently in Movable Camera.

The bots have audio sources in the following components:
###Body  
* Low Charge. Played once by the Battery script when the battery depletes to a designated level.
* Empty Battery. Played once by the Battery script when the battery is completely drained.
* Full Charge. Played once by the Battery script when the battery is filled to maximum charge.

###LWheelHitBox & RWheelHitBox
* Engine Sound. Played continuously by the WheelRotator script when the respective wheel is being used.

New sound effects can be created by adding an Audio Source component to a Game Object and dragging an audio file to the Audio Source in the editor. The Audio Source can then be accessed by scripts the same way as other components.