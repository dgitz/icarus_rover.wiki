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
 * Goal is at a fixed point (3,7)
 * Tune Gene for Steering Heading (Target only)

### Stage 2
 * Goal is at a random point, from ([-3,3],[5,9])
 * Tune Gene for Steering Heading (Target only)

### Stage 3
 * Goal is at a random point, anywhere in the Environment (except in a 6x6 meter box around Vehicle Origin)
 * Tune Gene for Steering Heading (Target Only)

### Stage 4
 * Goal is at a random point, anywhere in the Environment (except in a 6x6 meter box around Vehicle Origin)
 * Tune Genes:
    * Steering Heading (Target Only)
    * Throttle (Target Only)
    * Path Look-Ahead Distance Factor 

### Stage 5
 * Goal is at fixed point (0,10)
 * 4 Obstacle is present, at (0,5), (0,-5),(-5,0),(5,0) with diameter = 2
 * Tune Genes:
    * Steering Heading (Target + Front Sonar Beams)
    * Throttle (Target Only)
    * Path Look-Ahead Distance Factor 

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
