# ICARUS Rover Sonic Controller
[Code Repository](https://github.com/dgitz/icarus_rover_sc)


# Operation

# Troubleshooting


# Pinout
  PING1 = GPIO5
  PING2 = GPIO4
  PING3 = GPIO3

#Program
## Message Building & Writing Example
    uart.str(rc_port,string("$SON,"))
    uart.dec(rc_port,ping.Inches(PING1))
    uart.str(rc_port,string(","))
    uart.dec(rc_port,ping.Inches(PING2))
    uart.str(rc_port,string(","))
    uart.dec(rc_port,ping.Inches(PING3))
    uart.str(rc_port,string("*",CR,LF))
  
