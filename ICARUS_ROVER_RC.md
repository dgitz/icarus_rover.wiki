# ICARUS Rover Robot Controller
[Code Repository](https://github.com/dgitz/icarus_rover_rc)

The ICARUS Rover Robot Controller is made up of an ODroid-X2 running LUbuntu and ROS Groovy. 

![](http://fast-robotics.com/wp-content/uploads/2015/05/201211151702013304.jpg)

# Launch Files
## MANUAL
Purpose: Run System with person in command.

* Sonar Scan: ROS
* Map Building: ROS
* Path Generation: ROS
* Arm/Disarm: RC
* Motion: RC

|   _Node_                |    _Mode_      |
|:-----------------------:|:--------------:|
|Robot Controller         | MANUAL |
| Navigation Controller   | MANUAL |
| Motion Controller       | MANUAL |
| Sonic Controller        | MANUAL |
| Mapping | MANUAL |
| Mavlink | N/A |

## SIM
Purpose: Run Simulation (Training) with Matlab in command.
https://github.com/dgitz/icarus_rover_rc/blob/master/launch/Launch_SimRover.launch
* Sonar Scan: Matlab
* Map Building: ROS
* Path Generation: ROS
* Arm/Disarm: N/A
* Motion: Matlab

|   _Node_                |    _Mode_      |
|:-----------------------:|:--------------:|
|Robot Controller         | SIM            |
| Navigation Controller   | SIM |
| Motion Controller       | SIM |
| Sonic Controller        | SIM |
| Mapping | SIM |
| Mavlink | N/A |

## HYBRID
Purpose: Run System with Matlab generating Sensor Data, ROS executing commands including Motion, and Person in command of Arm/Disarm.  Simulation can be in _Manual Control_ or _Auto Navigation_ Mode.  When Simulation is in _Manual Control_, Robot executes drive movements based on where Simulation says it is based on Manual movements.  When Simulation is in _Auto Navigation_ Mode, Robot executes drive movements based on where Simulation says it is, Simulation updates movements based on its own generated drive commands.

* Sonar Scan: Matlab
* Map Building: ROS
* Path Generation: ROS
* Arm/Disarm: RC
* Motion: Matlab/ROS

|   _Node_                |    _Mode_      |
|:-----------------------:|:--------------:|
|Robot Controller         | AUTO |
| Navigation Controller   | AUTO |
| Motion Controller       | HYBRID |
| Sonic Controller        | SIM |
| Mapping | AUTO |
| Mavlink | N/A |

## AUTO
Purpose: System executes in full Autonomous mode.
* Sonar Scan: Matlab (Training); ROS (Validation)
* Map Building: ROS
* Path Generation: ROS
* Arm/Disarm: RC
* Motion: Matlab (Training); ROS (Validation)
  
|   _Node_                |    _Mode_      |
|:-----------------------:|:--------------:|
|Robot Controller         | AUTO |
| Navigation Controller   | AUTO |
| Motion Controller       | AUTO |
| Sonic Controller        | AUTO |
| Mapping | AUTO |
| Mavlink | N/A |


# ROS Nodes
## Robot Controller Node
 * Robot Controller stuff
 * Published Topics:
    * ICARUS_State ([std_msgs::int32](http://docs.ros.org/api/std_msgs/html/msg/Int32.html))
 * Subscribed Topics:
    * ICARUS_State ([std_msgs::int32](http://docs.ros.org/api/std_msgs/html/msg/Int32.html))

## Mavlink_Node
 * Connects Robot Controller to Motion Controller through MAVLink
 * Reads various MAVLink Messages (currently only using GPS and VFR)
 * Sends RC Commands
 * Published Topics:
 * Subscribed Topics:

## Motion_Controller_Node
 * Calculates Local Path based off Global Path and Sonar Readings.
 * Calculates Driving and Steering Commands.
 * Receives GPS data from Motion Controller and converts to UTM.
 * Published Topics:
   * ICARUS_Motion_Controller_Diagnostics ([icarus_rover_rc::Diagnostic](https://github.com/dgitz/icarus_rover_rc/blob/master/msg/ICARUS_Diagnostic.msg))
   * ICARUS_Rover_Pose ([geometry_msgs/pose2D](http://docs.ros.org/api/geometry_msgs/html/msg/Pose2D.html))
   * send_rc ([icarus_rover_rc::RC])
 * Subscribed Topics:
   * ICARUS_Rover_Command ([sensor_msgs::Joy](http://docs.ros.org/indigo/api/sensor_msgs/html/msg/Joy.html))
   * ICARUS_SimRover_Pose ([geometry_msgs/pose2D](http://docs.ros.org/api/geometry_msgs/html/msg/Pose2D.html))
   * gps ([sensor_msgs::NavSatFix])
   * vfr_hud ([icarus_rover_rc::VFR_HUD])
   * ICARUS_Rover_GlobalPath ([nav_msgs::Path])

## Sonic_Controller_Node 
 * Receives Sonic Messages from the Sonic Controller.
 * Builds Sonar Scan Message
 * Published Topics:
   * ICARUS_Sonic_Controller_Diagnostics ([icarus_rover_rc::Diagnostic](https://github.com/dgitz/icarus_rover_rc/blob/master/msg/ICARUS_Diagnostic.msg))
   * ICARUS_Sonar_Scan ([sensor_msgs::LaserScan](http://docs.ros.org/api/sensor_msgs/html/msg/LaserScan.html))
 * Subscribed Topics:
    * ICARUS_SimSonar_Scan ([sensor_msgs::LaserScan](http://docs.ros.org/api/sensor_msgs/html/msg/LaserScan.html))

## Navigation_Node
 * Generates Path for ICARUS Rover.
 * Generates Driving and Steering Commands.
 * Published Topics:
   * ICARUS_Navigation_Diagnostics ([icarus_rover_rc::Diagnostic](https://github.com/dgitz/icarus_rover_rc/blob/master/msg/ICARUS_Diagnostic.msg))
   * ICARUS_Rover_Control ([sensor_msgs::Joy](http://docs.ros.org/indigo/api/sensor_msgs/html/msg/Joy.html))
 * Subscribed Topics:
   * ICARUS_Rover_Pose ([geometry_msgs/pose2D](http://docs.ros.org/api/geometry_msgs/html/msg/Pose2D.html))
   * ICARUS_Sonar_Scan ([sensor_msgs::LaserScan](http://docs.ros.org/api/sensor_msgs/html/msg/LaserScan.html))
   * ICARUS_Rover_GlobalPath ([nav_msgs/Path](http://docs.ros.org/indigo/api/nav_msgs/html/msg/Path.html))
   

## Mapping_Node
  * Generates Occupancy Grid Map
  * Published Topics:
    * ICARUS_Mapping_Diagnostics ([icarus_rover_rc::Diagnostic](https://github.com/dgitz/icarus_rover_rc/blob/master/msg/ICARUS_Diagnostic.msg)
    * map ([nav_msgs/OccupancyGrid](http://docs.ros.org/jade/api/nav_msgs/html/msg/OccupancyGrid.html)
    * map_metadata ([nav_msgs/MapMetaData](http://docs.ros.org/api/nav_msgs/html/msg/MapMetaData.html)
    * ICARUS_Rover_GlobalPath ([nav_msgs/Path](http://docs.ros.org/indigo/api/nav_msgs/html/msg/Path.html))
  * Subscribed Topics:
   * ICARUS_Sonar_Scan ([sensor_msgs::LaserScan](http://docs.ros.org/api/sensor_msgs/html/msg/LaserScan.html))
   * ICARUS_Rover_Goal ([geometry_msgs::Pose2D])
## Targeting Node
 * Generates Driving and Steering Commands based on relative pose between Robot and Target.
 * Published Topics:
   * ICARUS_Targeting_Diagnostics ([icarus_rover_rc::Diagnostic](https://github.com/dgitz/icarus_rover_rc/blob/master/msg/ICARUS_Diagnostic.msg))
   * ICARUS_Target_Status ([icarus_rover_rc::ICARUS_Target_Status](https://github.com/dgitz/icarus_rover_rc/blob/master/msg/ICARUS_Target_Status.msg))
 * Subscribed Topics:
   * usb_cam/image_raw ([sensor_msgs::Image](http://docs.ros.org/api/sensor_msgs/html/msg/Image.html))

## Matlab_Node
 * All Simulation
 * Published Topics:
   * ICARUS_State ([std_msgs::int32](http://docs.ros.org/api/std_msgs/html/msg/Int32.html))
 * Subscribed Topics:
   * ICARUS_State ([std_msgs::int32](http://docs.ros.org/api/std_msgs/html/msg/Int32.html))

## Diagnostics_Node
 * Listens to all Diagnostic Messages and outputs to Diagnostics Controller to control Diagnostics Controller LCD and Diagnostic LED's.
 * Published Topics:
 * Subscribed Topics:
   * ICARUS_Main_Diagnostics (icarus_rover_rc::Diagnostic)
   * ICARUS_Motion_Controller_Diagnostics (icarus_rover_rc::Diagnostic)
   * ICARUS_Sonic_Controller_Diagnostics (icarus_rover_rc::Diagnostic)
   * ICARUS_Navigation_Diagnostics (icarus_rover_rc::Diagnostic)
   * ICARUS_Targeting_Diagnostics (icarus_rover_rc::Diagnostic)
   * ICARUS_Evolution_Diagnostics (icarus_rover_rc::Diagnostic)   



# Operation
## SSH Access
  1. Open a Putty Session
  2. ssh to: 192.168.1.9
  3. Use linaro/linaro

## Serial Port Access
  1. Attach a USB Cable.
  2. Open Device Manager and find which COM port to use.
  3. Open a Putty Session.
  4. Create a connection with this COM port and baudrate: 115200.

## Helpful Commands
1. Filter
`
rosbag filter <bagfile> Sensors_<bagfile> "topic=='Mavlink_Node/gps' or 'topic=='/Mavlink_Node/gps_state' or topoc=='/Sonic_Controller_Node/ICARUS_Sonar_Scan'"
`

1. Rostopic to csv
`
rostopic echo -b <bagfile> -p /topic
`

#Program
## Message Building Example
    char cmd[255];
    int temp1 = 127;
    memset(cmd,'\0',sizeof cmd);
    sprintf(cmd,"$SEN,123,"%d*\r\n",temp1);
## Message Writing Example
    wr = write(mc_device,cmd,sizeof(cmd)-1);
## Message Reading Example
    char buf = '\0';
    char response[255];
    int spot = 0;
    memset(response,'\0',sizeof response);
    do
    {
        res = read(mc_device,&buf,1);
        if (buf == '$') 
        {
            in_message_started = 1;
            in_message_completed = 0;
        }
        if(in_message_started == 1)
        {
            sprintf(&response[spot],"%c",buf);
            spot += res;
        }
      } while(buf != '*' && res > 0);
      in_message_started = 0;
      in_message_completed = 1;
      string in_message(response);
## Message Parsing Example
    if (in_message.compare(0,4,"$POS") == 0)
    {
        istringstream ss(in_message);
        string token;
        token_index = 0;
        while(getline(ss,token,',')) 
        {
            std::string::size_type sz;
            if(token_index == 1) { Pose_X = atof(token.c_str()); }
            if(token_index == 2) { Pose_Y = atof(token.c_str()); }
            if(token_index == 3) { Heading = atof(token.c_str()); }
            token_index++;
        }
    }

   