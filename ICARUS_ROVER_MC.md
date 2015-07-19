# ICARUS Rover Motion Controller
[Code Repository](https://github.com/dgitz/icarus_rover_mc)

[Base Code: APM 2.5 APMRover2](https://github.com/diydrones/ardupilot/tree/ArduPlane-release/APMrover2)
# Operation

# Troubleshooting
* avrdude: stk500v2_ReceiveMessage(): timeout
    * Use different USB Cable.

# Pinout
    APM output pin 1 = Servo.h pin 12 
    APM output pin 2 = Servo.h pin 11 
    APM output pin 3 = Servo.h pin 8 
    APM output pin 4 = Servo.h pin 7 
    APM output pin 5 = Servo.h pin 6 
    APM output pin 6 = Servo.h pin 3 
    APM output pin 7 = Servo.h pin 2
    APM output pin 8 = Servo.h pin 5

#Program
## Message Building Example
## Message Writing Example
    Serial2.print("$POS,");
    Serial2.print(pos_x,2);
    Serial2.print(",");
    Serial2.print(pos_y,2);
    Serial2.print(",");
    Serial2.print(heading,2);
    Serial2.println("*");
## Message Reading Example
    void serialEvent2() {
      while ((Serial2.available()>0) && (in_message_completed == 0)) {
        char inChar = (char)Serial2.read(); 
        if (inChar == '$')
        {
           in_message_started = 1;
        }
        if (in_message_started == 1)
        {
          in_message += inChar;
        }
        if (inChar == '*') 
        {
          in_message_completed = 1;
          in_message_started = 0;
        }
      }
    }
## Message Parsing Example
    if (in_message.substring(0,4) == "$NAV")
    {
        Serial.print("Got NAV Message: ");
        value1 = getValue(in_message,',',1).toInt();
        value2 = getValue(in_message,',',2).toInt();
        SteerServo.write(value2);
        DriveMotor.write(value1);
        Serial.print(value1);
        Serial.print(" ");
        Serial.println(value2);
    }
    else if(in_message.substring(0,4) == "$SEN")
    {
        Serial.println("Got SEN Message.");
    }

    String getValue(String data, char separator, int index)
    {
        int found = 0;
        int strIndex[] = {0, -1  };
        int maxIndex = data.length()-1;
        for(int i=0; i<=maxIndex && found<=index; i++)
        {
            if(data.charAt(i)==separator || i==maxIndex)
            {
                found++;
                strIndex[0] = strIndex[1]+1;
                strIndex[1] = (i == maxIndex) ? i+1 : i;
            }
        }
        return found>index ? data.substring(strIndex[0], strIndex[1]) : "";
    }
