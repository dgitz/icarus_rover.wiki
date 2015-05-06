# ICARUS Rover Robot Controller
The ICARUS Rover Robot Controller is made up of an ODroid-X2 running LUbuntu and ROS Groovy.  

# Operation
## SSH Access
  1. Open a Putty Session
  2. ssh to: 10.0.0.10
  3. Use linaro/linaro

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

   