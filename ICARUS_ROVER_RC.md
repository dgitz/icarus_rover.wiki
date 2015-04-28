# ICARUS Rover Robot Controller
The ICARUS Rover Robot Controller is made up of an ODroid-X2 running LUbuntu and ROS Groovy.  
#Program

## Message Building Example
    char cmd[255];
    int temp1 = 127;
    memset(cmd,'\0',sizeof cmd);
    sprintf(cmd,"$SEN,123,"%d*\r\n",temp1);
## Message Writing Example
    wr = write(mc_device,cmd,sizeof(cmd)-1);
## Message Parsing Example

## Message Reading Example
   