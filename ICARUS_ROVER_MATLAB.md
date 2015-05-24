# ICARUS Rover Matlab Simulator
[Code Repository](https://github.com/dgitz/icarus_rover_sim)

# ROS Nodes
## Mapping_Node
 * Generates Occupancy Grid Map based on Sonar data and Pose data.
 * Published Topics:
   * ICARUS_Mapping_Diagnostics ([icarus_rover_rc::Diagnostic](https://github.com/dgitz/icarus_rover_rc/blob/master/msg/ICARUS_Diagnostic.msg))
   * ICARUS_SimRover_Pose ([geometry_msgs/pose2D](http://docs.ros.org/api/geometry_msgs/html/msg/Pose2D.html))
   * ICARUS_SimSonar_Scan ([sensor_msgs::LaserScan](http://docs.ros.org/api/sensor_msgs/html/msg/LaserScan.html))
 * Subscribed Topics:
   * ICARUS_SimOccupancyGrid ([nav_msgs/OccupancyGrid](http://docs.ros.org/api/nav_msgs/html/msg/OccupancyGrid.html))