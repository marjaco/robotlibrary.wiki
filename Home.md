# Documentation for the robotlibrary
## Installation
Download the code and upload the code to the main directory on the Raspberry Pi Pico.
## Usage
### SMARS robot
This is example code to let the robot move forward and stop at obstacles. 
```
from robotlibrary.robot import Robot
r = Robot(False)
r.set_speed(80)
while r.get_dist() >20:
  pass
r.emergency_stop()
``` 
[Documentation of the classes](https://github.com/marjaco/robotlibrary/wiki/Robot)