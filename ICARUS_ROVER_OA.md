# ICARUS ROVER OBSTACLE AVOIDANCE

## Introduction
The primary Obstacle Avoidance algorithms are developed using a Matlab based simulation of the ICARUS Rover (here, the **SimRover**).  This algorithm works by:
 1. A random environment with Obstacles is constructed.
   * To simplify computation, these Obstacles are created as circles with varying diameters.
 1. A Starting Pose and a Goal Pose are created, and the SimRover is placed at the Starting Pose.
 1. The SimRover, using its SonarTurret locates Obstacles in its vicinity and creates an Occupancy Grid map.
 1. The SimRover generates a path from its current Pose to the Goal Pose.
 1. The SimRover moves along this path.
 1. This path is updated continuously as new sensor data is made available.

Within this project there are several parameters that are tunable to optimize the movements of the SimRover.  These parameters are:
  *

These parameters are tuned during the [Evolutionary Algorithm Project](https://github.com/dgitz/icarus_rover/wiki/ICARUS_ROVER_EA) and validated during the [Live Validation Project](https://github.com/dgitz/icarus_rover/wiki/ICARUS_ROVER_LIVE).

## Tasks
* Develop Vehicle simulation for Ackermann steering UGV based on real-world parameters. - DONE
* Develop simulation of rotating Sonar Sensors. - DONE
* Develop simulated environment that includes circular Obstacles. - DONE
* Develop mapping code between Sonar Sensors and Occupancy Grid. - IN WORK
* Develop Obstacle Avoidance code based on Obstacles and random goal position. - NOT STARTED

## Operating-Instructions
### Vehicle Parameters

`Vehicle.Width = 12; %Inches`

`Vehicle.Length = 18; %Inches`

`Vehicle.Current_Point_Angle = 290; %Degrees`

`Vehicle.Max_Speed = 10; %Inches/Second`

`Vehicle.Max_Left = -30; %Degrees`

`Vehicle.Max_Right = 30; %Degrees`

`Vehicle.Wheel_Radius = 3; %Inches`

### Sonar Parameters

`Sonar_Beamwidth %Degrees`

`Sonar_Max_Distance %Inches`

`SonarSensor_MaxAngle %Degrees`

`SonarSensor_MinAngle %Degrees`

### Environment & Obstacle Parameters

`Room_Width = 255; %Inches`

`Room_Height = 255; %Inches`

`Obstacle_Density = .3; %Percent`

`Obstacle_Small_Diameter = 5; %Inches`

`Obstacle_Large_Diameter = 50; %Inches`

### Test Scripts

* TestSensorSweep: Sweeps Sonar Sensors back and forth
* TestVehicleRandomWalk: Randomly drives Vehicle around Environment
* TestOccupancyGrid: Tests Occupancy Grid functionality

## References
[Mathworks Occupancy Grid Example](http://www.mathworks.com/help/robotics/examples/updating-an-occupancy-grid-from-range-sensor-data.html)

[D* Lite Search](http://idm-lab.org/bib/abstracts/papers/aaai02b.pdf)

[ROS gmapping Stack](http://wiki.ros.org/gmapping)

[ROS LaserScan Message](http://docs.ros.org/api/sensor_msgs/html/msg/LaserScan.html)

[ROS navigation Stack](http://wiki.ros.org/navigation)