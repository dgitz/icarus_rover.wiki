# ICARUS_ROVER_EA
## Early Videos
[EA Stage 2](https://youtu.be/9-0aoI1ypAc)
[EA Stage 3 Extended](https://youtu.be/qaKHvSgZdb8)
[EA Stage 3 w/ Explanation]( https://youtu.be/w_1Q8Uw_i_A)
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
    * Steering Heading (Target + Sonar Beams 6,8)
    * Throttle (Target + Sonar Beam 7)
    * Path Look-Ahead Distance Factor 
![](https://dl.dropboxusercontent.com/u/23040168/icarus_rover/media/development/evolutionlearning/Trial_2/Matlab_EA_Stage2.png)

### Stage 3
 * Pm = 0.2
 * Time Threshold: 180 seconds.
 * Goal is at fixed point (10,10)
 * Grid of Obstacles placed at equal intervals
 * Obstacle Density: 3.14%
 * Tune Genes:
    * Steering Heading (Target + Sonar Beams 5,6,7,9))
    * Throttle (Target + Sonar Beams 6,7,8)
    * Path Look-Ahead Distance Factor 
![](https://dl.dropboxusercontent.com/u/23040168/icarus_rover/media/development/evolutionlearning/Trial_2/Matlab_EA_Stage3.png)

### Stage 4
 * Pm = 0.1
 * Time Threshold: 180 seconds.
 * Goal is at fixed point (10,10)
 * Random Obstacles
 * Obstacle Density: 5.69%
 * Tune Genes:
    * Steering Heading (Target + Front Left Sonar Beam, Front Right Sonar Beam)
    * Throttle (Target + Front Sonar Beam)
    * Path Look-Ahead Distance Factor 
![](https://dl.dropboxusercontent.com/u/23040168/icarus_rover/media/development/evolutionlearning/Trial_2/Matlab_EA_Stage4.png)

### Stage 5
 * Pm = 0.1
 * Time Threshold: 180 seconds.
 * Goal is at fixed point (10,-10)
 * Random Obstacles
 * Obstacle Density: 10.0%
 * Tune Genes:
    * Steering Heading (Target + Front Left Sonar Beam, Front Right Sonar Beam)
    * Throttle (Target + Front Sonar Beam)
    * Path Look-Ahead Distance Factor 
![](https://dl.dropboxusercontent.com/u/23040168/icarus_rover/media/development/evolutionlearning/Trial_2/Matlab_EA_Stage5.png)

### Stage 6
 * Pm = 0.1
 * Time Threshold: 180 seconds.
 * Goal is at fixed point (-10,10)
 * Random Obstacles
 * Obstacle Density: 20.0%
 * Tune Genes:
    * Steering Heading (Target + Front Left Sonar Beam, Front Right Sonar Beam)
    * Throttle (Target + Front Sonar Beam)
    * Path Look-Ahead Distance Factor 
![](https://dl.dropboxusercontent.com/u/23040168/icarus_rover/media/development/evolutionlearning/Trial_2/Matlab_EA_Stage6.png)