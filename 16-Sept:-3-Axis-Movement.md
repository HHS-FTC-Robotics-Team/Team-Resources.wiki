With mecanum wheels added to the robot, our bot has 3 axes of movement: tank driving forward or backward, strafing left or right, and turning clockwise or anticlockwise. The goal of our meeting was to come up with a way to control all 3 types of movement using our robot controller.

With the left and right joysticks on our controller, we had four variables to work with: right joystick x, right joystick y, left joystick x, and left joystick y. We decided to assign three of these variables to each of the methods of movement. Each of the variables on the controller would produce a value from 0 - 1. However, because there are 3 types of movement, we had to find a way to combine different methods of movement without receiving a joystick input of over 1.

Our initial idea was to average the inputs we got from each controller variable to get one motor power value. While this enabled us to move on all three axes as well as combine axes, it reduced the maximum power by 2/3, because if only one variable was assigned a value, it was averaged along with 2 zeroes.

Other ideas that could replace this system was cutting off the values at 1 or using a different function (other than a linear function) to model the way the variable values corresponded to motor power. Using different functions would manipulate the sensitivity in different areas of the power "spectrum". For example, with one function, the motor power would be pushed either extremely high or low, while in another, the the joystick would have to be pushed very far to produce a very high or low motor power.

