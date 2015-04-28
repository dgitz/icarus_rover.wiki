# ICARUS_ROVER_MC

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
        Serial.println("Got NAV Message.");
      }
