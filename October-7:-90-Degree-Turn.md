Oct 7 Summary: Today we worked on being able to turn the robot to almost precisely 90 degrees autonomously. Anish and Evangelina worked out how many clicks it would take for the robot. Carlo and Omid worked on creating the code that would define the angle that the route hub communicates.

Next Class we will be working on driving the robot on the test field.

During this meeting, we tried to make our robot turn exactly 90 degrees around itself. We did this by using the encoders on our motors - if we knew how far each wheel needed to travel, we could write code that would have precise and reproducible results. First, we had to find out the circle that our wheels would travel on. We decided that the circle would have a diameter of the diagonal distance from wheel to the other on our robot. With a quick online search, we also found that our encoder measured one full rotation of the motor with 1440 "clicks". Then, with the circumference of the wheels, we could write our code. However, we found out two things immediately: (1) the encoder count would have to be reset to zero before the code was run and (2) the motors could not stop immediately. This meant that

![](https://github.com/HHS-FTC-Robotics-Team/Team-Resources/blob/master/images/20191005_112815(1).jpg)
![](https://github.com/HHS-FTC-Robotics-Team/Team-Resources/blob/master/images/20191007_152845.jpg)
![](https://github.com/HHS-FTC-Robotics-Team/Team-Resources/blob/master/images/20191007_152848.jpg)
![](https://github.com/HHS-FTC-Robotics-Team/Team-Resources/blob/master/images/20191007_152849.jpg)
![](https://github.com/HHS-FTC-Robotics-Team/Team-Resources/blob/master/images/20191007_152903.jpg)
![](https://github.com/HHS-FTC-Robotics-Team/Team-Resources/blob/master/images/20191007_152905.jpg)
![](https://github.com/HHS-FTC-Robotics-Team/Team-Resources/blob/master/images/20191007_160508.jpg)
![](https://github.com/HHS-FTC-Robotics-Team/Team-Resources/blob/master/images/20191007_161620(1).jpg)
![](https://github.com/HHS-FTC-Robotics-Team/Team-Resources/blob/master/images/20191007_161620.jpg)

[90 Degree Turn Video](https://github.com/HHS-FTC-Robotics-Team/Team-Resources/blob/master/images/20191007_154415.mp4)

