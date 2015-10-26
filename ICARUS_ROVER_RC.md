# ICARUS Rover Robot Controller
[Code Repository](https://github.com/dgitz/icarus_rover_rc)

The ICARUS Rover Robot Controller is made up of an ODroid-X2 running LUbuntu and ROS Groovy. 

![](http://fast-robotics.com/wp-content/uploads/2015/05/201211151702013304.jpg)

# ROS Nodes
## Robot_Controller_Node
 * Main Node for the Robot Controller
 * Published Topics:
   *  ICARUS_Robot_Controller_Diagnostics ([icarus_rover_rc::Diagnostic](https://github.com/dgitz/icarus_rover_rc/blob/master/msg/ICARUS_Diagnostic.msg))
 * Subscribed Topics:

## Motion_Controller_Node
 * Connects to Motion Controller via MAVLink.
 * Calculates Local Path based off Global Path and Sonar Readings.
 * Transmits Driving and Steering Commands to the Motion Controller.
 * Receives GPS data from Motion Controller and converts to UTM.
 * Published Topics:
   * ICARUS_Motion_Controller_Diagnostics ([icarus_rover_rc::Diagnostic](https://github.com/dgitz/icarus_rover_rc/blob/master/msg/ICARUS_Diagnostic.msg))
   * ICARUS_Rover_Pose ([geometry_msgs/pose2D](http://docs.ros.org/api/geometry_msgs/html/msg/Pose2D.html))
   * ICARUS_Rover_Command ([sensor_msgs::Joy](http://docs.ros.org/indigo/api/sensor_msgs/html/msg/Joy.html)) 
   * send_rc ([icarus_rover_rc::RC])
 * Subscribed Topics:
   * ICARUS_Rover_RemoteControl ([sensor_msgs::Joy](http://docs.ros.org/indigo/api/sensor_msgs/html/msg/Joy.html))
   * ICARUS_SimRover_Pose ([geometry_msgs/pose2D](http://docs.ros.org/api/geometry_msgs/html/msg/Pose2D.html))
   * ICARUS_Sonar_Scan ([sensor_msgs::LaserScan](http://docs.ros.org/api/sensor_msgs/html/msg/LaserScan.html))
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
   * ICARUS_Path ([nav_msgs/Path](http://docs.ros.org/indigo/api/nav_msgs/html/msg/Path.html))
   * ICARUS_Rover_Control ([sensor_msgs::Joy](http://docs.ros.org/indigo/api/sensor_msgs/html/msg/Joy.html))
 * Subscribed Topics:
   * ICARUS_Rover_Pose ([geometry_msgs/pose2D](http://docs.ros.org/api/geometry_msgs/html/msg/Pose2D.html))
   * ICARUS_OccupancyGrid ([nav_msgs/OccupancyGrid](http://docs.ros.org/api/nav_msgs/html/msg/OccupancyGrid.html))

## Mapping_Node
  * Substitute for gmapping?
  * Generates Occupancy Grid Map
  * Published Topics:
    * ICARUS_Mapping_Diagnostics ([icarus_rover_rc::Diagnostic](https://github.com/dgitz/icarus_rover_rc/blob/master/msg/ICARUS_Diagnostic.msg)
    * map ([nav_msgs/OccupancyGrid](http://docs.ros.org/jade/api/nav_msgs/html/msg/OccupancyGrid.html)
    * map_metadata ([nav_msgs/MapMetaData](http://docs.ros.org/api/nav_msgs/html/msg/MapMetaData.html)
  * Subscribed Topics:
   * tf
   * ICARUS_Sonar_Scan ([sensor_msgs::LaserScan](http://docs.ros.org/api/sensor_msgs/html/msg/LaserScan.html))
  -- OR -- 
   * ICARUS_SimSonar_Scan ([sensor_msgs::LaserScan](http://docs.ros.org/api/sensor_msgs/html/msg/LaserScan.html))

## Targeting Node
 * Generates Driving and Steering Commands based on relative pose between Robot and Target.
 * Published Topics:
   * ICARUS_Targeting_Diagnostics ([icarus_rover_rc::Diagnostic](https://github.com/dgitz/icarus_rover_rc/blob/master/msg/ICARUS_Diagnostic.msg))
   * ICARUS_Target_Status ([icarus_rover_rc::ICARUS_Target_Status](https://github.com/dgitz/icarus_rover_rc/blob/master/msg/ICARUS_Target_Status.msg))
 * Subscribed Topics:
   * usb_cam/image_raw ([sensor_msgs::Image](http://docs.ros.org/api/sensor_msgs/html/msg/Image.html))

## Learning Node
 * Published Topics:
   * ICARUS_Evolution_Diagnostics ([icarus_rover_rc::Diagnostic](https://github.com/dgitz/icarus_rover_rc/blob/master/msg/ICARUS_Diagnostic.msg))
 * Subscribed Topics:

## usb_cam
  * Published Topics:
    * usb_cam/image_raw ([sensor_msgs::Image](http://docs.ros.org/api/sensor_msgs/html/msg/Image.html))
  * Subscribed Topics: None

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


# Launch Files
## SimRover
### Topic List
    /Mapping_Node/ICARUS_Rover_GlobalPath
    /Mapping_Node/ICARUS_SimOccupancyGrid
    /Matlab_Node/ICARUS_SimRover_Goal
    /Matlab_Node/ICARUS_SimRover_Pose
    /Matlab_Node/ICARUS_SimSonar_Scan
    /Motion_Controller_Node/ICARUS_Motion_Controller_Diagnostic
    /Sonic_Controller_Node/ICARUS_Sonar_Scan
    /Sonic_Controller_Node/ICARUS_Sonic_Controller_Diagnostic

# Operation
## SSH Access
  1. Open a Putty Session
  2. ssh to: 10.0.0.13
  3. Use linaro/linaro

## Serial Port Access
  1. Attach a USB Cable.
  2. Open Device Manager and find which COM port to use.
  3. Open a Putty Session.
  4. Create a connection with this COM port and baudrate: 115200.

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

   