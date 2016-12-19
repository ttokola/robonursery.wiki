Related script: [BallJoint.cs](../blob/master/Assets/Scripts/Bot/BallJoint.cs)

Ball joint is an implementation of arm movement using a [PID controller](https://en.wikipedia.org/wiki/PID_controller) to control the vertical and horizontal angles of the arm. The ball joint script itself has to be attached to the gameobject containing the rigidbody for the arm part to which we want to attach the ball joint. For the robots, the ball joints are attached to the upper- and lower arms.

The SetAngle function of the ball joint should not be called directly from custom sequence scripts - instead, use the helper functions provided in [[Arm controls]].

If arm movement seems too fast or jerky, you can fine-tune many of the PID parameters of the ball joint through the inspector - check inspector tooltips and related script file for further instructions.