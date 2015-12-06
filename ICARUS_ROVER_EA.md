# ICARUS_ROVER_EA
## Trials

### Trial 1
1. 100 Points per Sonar Beam
1. 5 Sonar Sensors total
1. Population Size = 20

### Trial 2
1. 10 Points per Sonar Beam
1. 13 Sonar Sensors total
1. Population Size = 50


## Learning Stages

### Stage 1
 * Pm = 0.25
 * Time Threshold: 25 seconds.
 * Goal is at a fixed point (3,7)
 * Tune Genes:
    * Steering Heading (Target + Front Sonar Beams)
    * Throttle (Target Only)
    * Path Look-Ahead Distance Factor 
![](https://dl.dropboxusercontent.com/u/23040168/icarus_rover/media/development/evolutionlearning/Trial_2/Matlab_EA_Stage1.png)

### Stage 2
 * Pm = 0.1
 * Time Threshold: 50 seconds.
 * Goal is at fixed point (0,10)
 * 5 Obstacle is present, at (-2.5,5), (2.5,5), (0,-5),(-5,0),(5,0) with diameter = 2
 * Obstacle Density: 1.7%
 * Tune Genes:
    * Steering Heading (Target + Front Left Sonar Beam, Front Right Sonar Beam)
    * Throttle (Target + Front Sonar Beam)
    * Path Look-Ahead Distance Factor 
![](https://dl.dropboxusercontent.com/u/23040168/icarus_rover/media/development/evolutionlearning/Trial_2/Matlab_EA_Stage2.png)

### Stage 3
 * Pm = 0.2
 * Time Threshold: 180 seconds.
 * Goal is at fixed point (10,10)
 * Grid of Obstacles placed at equal intervals
 * Obstacle Density: 3.14%
 * Tune Genes:
    * Steering Heading (Target + Front Left Sonar Beam, Front Right Sonar Beam)
    * Throttle (Target + Front Sonar Beam)
    * Path Look-Ahead Distance Factor 
![](https://dl.dropboxusercontent.com/u/23040168/icarus_rover/media/development/evolutionlearning/Trial_2/Matlab_EA_Stage3.png)

### Stage 4
 * Pm = 0.1
 * Time Threshold: 180 seconds.
 * Goal is at fixed point (10,10)
 * Random Obstacles
 * Obstacle Density: ?
 * Tune Genes:
    * Steering Heading (Target + Front Left Sonar Beam, Front Right Sonar Beam)
    * Throttle (Target + Front Sonar Beam)
    * Path Look-Ahead Distance Factor 
![](https://dl.dropboxusercontent.com/u/23040168/icarus_rover/media/development/evolutionlearning/Trial_2/Matlab_EA_Stage4.png)

### Stage 6
 * Goal is at fixed point (0,10)
 * 4 Obstacle is present, at (0,5), (0,-5),(-5,0),(5,0) with diameter = 2
 * Tune Genes:
    * Steering Heading (Target + Front Sonar Beams)
    * Throttle (Target + Front Sonar Beams)
    * Path Look-Ahead Distance Factor 

### Stage 7
 * Goal is at fixed point (0,10)
 * 4 Obstacle is present, at (0,5), (0,-5),(-5,0),(5,0) with diameter = 2
 * Tune Genes:
    * Steering Heading (Target + All Sonar Beams)
    * Throttle (Target + Front Sonar Beams)
    * Path Look-Ahead Distance Factor 

### Stage 8
 * Goal is at fixed point (0,10)
 * 4 Obstacle is present, at (0,5), (0,-5),(-5,0),(5,0) with diameter = 2
 * Tune Genes:
    * Steering Heading (Target + All Sonar Beams)
    * Throttle (Target + All Sonar Beams)
    * Path Look-Ahead Distance Factor 

### Stage 9
 * Goal is at random point
 * Random number of obstacles
   * Density: .05
   * Min Diameter: .1
   * Max Diameter: .25
   * Max Count: 5
 * Tune Genes:
    * Steering Heading (Target + All Sonar Beams)
    * Throttle (Target + All Sonar Beams)
    * Path Look-Ahead Distance Factor 
