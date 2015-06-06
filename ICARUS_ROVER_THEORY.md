#ICARUS Rover Theory

# Rover Design
The ICARUS Rover is constructed from an OEM Chassis, with 4WD and Ackermann steering.  It features 1 DC motor that controls the power going to each wheel, and 1 Servo that controls the steering angle of the Front Wheels.  The Rover also includes a suite of electronics including: XX

The ICARUS SimRover is based on the ICARUS Rover and matches the vehicle's physical and dynamic parameters, such as Wheel base, Max Speed, Acceleration, etc.  A full list of these parameters can be found here: XX

# Localization

# Environment Construction

The Environment the Rover must navigate is designed to be cluttered.  In the simulation this is accomplished by building Obstacles of varying diameters XX.
# Navigating an Environment

For normal operation the basic purpose of the ICARUS Rover is to navigate cluttered environments.  It accomplishes this using various sensors and navigation algorithms.  The main sensors responsible for this are a ring of Ultrasonic Sensors.  For navigation, the Rover performs 2 main tasks, Path Planning and Trajectory Planning.  Path Planning is accomplished using the Sonar Ring, which generates an Occupancy Grid that is used to create (along with a pre-determined Target Pose) a Global Path using the standard A* Search Algorithm.  To navigate between each point on the Global Path, Trajectory Planning is used to create a Local Path again using information from the Sonar Ring, which uses a form of a Weighted Sum algorithm to avoid any obstacles while navigating to each point.

![](https://dl.dropboxusercontent.com/u/23040168/ROVER/THEORY/TrajectoryAlgorithm.png)
# Tuning

# Validation
