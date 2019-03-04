# Welcome to the ArduinoAVC wiki!
This wiki should help explain this old AVC bot, and make it easy to modify in future.

## Basic Usage
The robot has a few different programs loaded onto it. The active program can be set by the small DIP Switch at the back of the robot, on the small piece of perfboard. The program is set as binary into the dipswitch (i.e. Switch 1 is on, switch 2 is off is program 1. Switch 1 and 2 are both on, program 3 is selected), and the programs loaded into each position are as follows:

```
0: Basic PID line follower
1: Basic obstacle avoidance - Just roams around avoiding anything in it's way
2: PID line follower that will also skirt around any obstacle on the line - Kinda works
3: Currently unset
```

## 3D Model
A model of the robot and all its components can be found here: https://cad.onshape.com/documents/133903e00d8b23c78422a35f/w/250ed48e5c9fe003dc7c9450/e/bf2632119127f12285309154