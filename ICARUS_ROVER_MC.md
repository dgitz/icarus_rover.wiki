# ICARUS_ROVER_MC

# Operation
## CLI Mode
* Open Serial Terminal w/ Baudrate: 115200.  Press "zzz".

# Troubleshooting
* avrdude: stk500v2_ReceiveMessage(): timeout
    * Use different USB Cable.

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
