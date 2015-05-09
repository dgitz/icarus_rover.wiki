# ICARUS Rover Sonar Turret

The Sonar Turret consists of a ring of Parallax Ping Sensors to be used to map and navigate a complex & dense environment.

Since most inexpensive ultrasonic sensors have a fairly wide (~30 degree) beamwidth and operate at a similar and unchangable frequency, there is a high rick of "ghost echoes", one sonar receiving a transmission from another sonar, or sonar transmissions getting multi-path distortion from bouncing off different obstacles. It is advantageous for mapping & navigation tasks to overlap coverage of the sensors, which raises some issues.

A good way to solve these issues is to not allow the sonars to transmit continuously, but to trigger them in a pre-defined sequence that will mitigate the issue of ghost echoes.

![](http://fast-robotics.com/wp-content/uploads/2015/04/SensorTurretAssy.png)

![](http://fast-robotics.com/wp-content/uploads/2015/04/SensorTurretAssyBeam.png)