The robot has the following components (Links will focus on the appropriate heading):

- [The main Arduino Uno](#arduino-uno)
- [Motor Shield](#motor-shield). This appears to be a custom Victoria motor driver board, Arthur can probably tell us more about this.
- [Sharp IR ranging sensors](#sharp-ir-sensors)
- [Pololu Metal Gearmotors](#motors)
- [A small piece of perfboard](#perfboard). Provides power connections, a toggle switch, a status LED, and a small two way DIP switch.  There is a row of headers on this perfboard to interface with these components.
- [A 2S LiPo](#battery)
- [3D printed chassis](#chassis)
- [A Pololu QTR sensor array](#sensor-array)

All components covered under separate headings below

## Arduino Uno
This is the main control board, it sits underneath the motor shield. 

The current pin mapping is as follows (This diagram can be found in the `img` directory of the repository):

![Pinout diagram for the robot's Arduino Uno](https://github.com/SamGriffen/ArduinoAVC/blob/master/img/pinout.png)

## Motor Shield
The motor shield is labelled "Vicmoto" which suggests it is a custom built motor driver board, so documentation was hard to find. With a bit of poking I found that the motors respond in a weird way.

Putting power on pin D3 will drive the right motor forwards (This is a PWM pin, so motor speed can be modulated). If pin D12 is pulled `HIGH` at the same time, the motor will rotate backward at the speed set by pin D3. This is the same for the left motor, with pin D11 modulating speed, and pin D13 setting the direction.

Motors are attached via the screw terminals at the bottom of the board. Port A is the right motor, port B is the left motor.

It is also worth noting the power rails at the other end of the board. There is a row of +5V and GND connectors for powering sensors.

## Sharp IR Sensors
I have not yet tested these, but they appear to be [these "GP2Y0A41SK0F" Sharp IR Sensors](https://www.pololu.com/file/0J713/GP2Y0A41SK0F.pdf).

The sensors are connected to analog pins as per the pinout diagram provided above [(Also available here)](https://github.com/SamGriffen/ArduinoAVC/blob/master/img/pinout.png).

## Motors
The motors are simple DC micro gearmotors, likely one of [these](https://www.pololu.com/category/60/micro-metal-gearmotors).

## Perfboard
I have put together a piece of perfboard containing a toggle switch for controlling power from the battery, a status LED, and a two way DIP switch. This can be found on the same mount as the XT60 battery connector.

These components are interfaced with the row of female header pins at the top of the board. Pin 0 has been labelled, but if the label is missing, it is the furthest pin in the header at the toggle switch side.

The pins are as follows:
```
[0] Voltage in - This is the positive connection from the battery
[1] Ground (From battery)
[2] Voltage out - Connected to the other side of the toggle switch, only provides power when switch closed.
[3] Ground
[4] Status LED control
[5] DIP Switch 1
[6] DIP Switch 2
```

### Battery Connector
There is a short female XT60 - Male header pins connector that connects the battery to pins 0 and 1 on the perfboard. Ensure the polarity is correct.

### Power Out Connector
There is another short connector, this one male header pins - male header pins that jumps power from the perfboard to the power connector at the bottom right of the motor driver board. This can be hard to connect to the motor driver board, so try to avoid unplugging it. Again, ensure correct polarity.

### Status LED
When this pin is pulled `HIGH`, the LED will glow blue. There is already a 220 Ohm resistor in parallel with the LED, so there is no need for an additional one. Simply connect pin 4 of the perfboard to a digital pin.

### DIP Switch
This switch is intended to be used to switch between different modes in the robot software. They are connected to analog pins as per the pinout diagram, however the analog pins must be configured as pin mode `INPUT_PULLUP`, and must be read as digital pins. The fact that they are to be configured with internal pullup resistors means that the reading will be inverted. When pin 5 reads `HIGH`, switch 1 is off, when it reads `LOW`, the switch is connected.

## Battery
The battery in the robot is a 2S LiPo. Specifically, the design is built around [this battery from HobbyKing](https://hobbyking.com/en_us/zippy-compact-1300mah-2s-40c-lipo-pack.html), but any battery with similar specs should work.

## Chassis
As mentioned in the README, the model for the robot can be found [through this link](https://cad.onshape.com/documents/133903e00d8b23c78422a35f/w/250ed48e5c9fe003dc7c9450/e/bf2632119127f12285309154).

## Sensor Array
The line sensor is a pololu ATR array - Unsure of exactly what type, but one of [these](https://www.pololu.com/product/961). 

It is worth noting that the little SMT reflectance sensors that are mounted to the array are easily knocked off. They are easy enough to replace, they are 'QRE1113GR
SMT Reflective Object Sensors', I found an eBay link for them [here](https://www.ebay.com/itm/10-x-QRE1113GR-SOP-4-SMT-Reflective-Object-Sensor/183223752701?hash=item2aa8fc97fd:g:P6gAAOSwZNBa-Doz), but I am sure they can be found in many other places.
