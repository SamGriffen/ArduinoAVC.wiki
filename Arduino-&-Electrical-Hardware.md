The robot has the following components:

- The main Arduino Uno.
- A motor shield that appears to be a custom Victoria motor driver board, Arthur can probably tell us more about this.
- Three Sharp IR ranging sensors.
- Two Pololu micro metal gearmotors, unsure on gear ratio.
- A small piece of perfboard with power connections, a toggle switch, a status LED, and a small two way DIP switch.  There is a row of headers on this perfboard to interface with these components.
- A 2S LiPo
- 3D printed chassis

All components covered under separate headings below

## Arduino Uno
This is the main control board, it sits underneath the motor shield. 

The current pin mapping is as follows (This diagram can be found in the `img` directory of the repository):

![Pinout diagram for the robot's Arduino Uno](https://github.com/SamGriffen/ArduinoAVC/blob/master/img/pinout.png)