# ICARUS Rover Diagnostics
The ICARUS Rover Diagnostics are ROS Messages defined by 5 Fields:

## Field 1: System

| Field 1 | Description |
| :------:|:-----------------------------------|
| 1| Rover|
| 2| Not Used, Reserved for Future Use: Additional Vehicle |
| 3| Not Used, Reserved for Future Use: Additional Vehicle |
| 4|Not Used, Reserved for Future Use: Additional Vehicle |
|5| Ground Station|
|6| Not Used, Reserved for Future Use: Additional Ground Station|
|7| Remote Control|
|8|  Not Used, Reserved for Future Use |
| 9|  Not Used, Reserved for Future Use|

## Field 2: SubSystem
| Field 1 | Field 2 | Description |
| :------:|:-------:|:-----------------------------------|
|X|0|Entire System|
|1|1| Robot Controller|
|1|2| Motion Controller|
|1|3|Sonic Controller|

## Field 3: Diagnostic_Type
| Field 3 | Description |
| :------:|:-----------------------------------|
|0|No Error|
|1|Electrical|
|2|Software|
|3|Communications|
|4|Sensors|
|5|Actuators|
|6|Data Storage|
|9|General Error|

## Field 4: Severity
| Field 4| Description |
| :------:|:-----------------------------------|
|0|No Error|
|1| Information|
|2| Minimal|
|3|Caution|
|4|Severe|
|5|Emergency|

## Field 5: Diagnostic_Message
| Field 5| Description |
| :------:|:-----------------------------------|
|0|No Error, Normal Operation|
|1|Initializing|
|2|Initialization Error|
|3|General Error|
|4|Dropping Packets |
|5|Missing Heartbeats |
|6|Device not Present or Available|

