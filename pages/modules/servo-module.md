# Description
Uses the PWM controler of the ESP32 to drive a servo motor. Handles initialization, position control and speed limitation.

# Settings
* `pin` -- integer, output pin used for controling the servo.
* `frequency`-- unsigned integer, frequency of the PWM signal as specified in the servo data sheet. Defaults to 50 Hz.
* `minDuty` -- unsigned integer, minimal active time during one PWM period in microseconds as specified in the data sheet. Defaults to 1000 µs.
* `maxDuty` -- unsinged integer, maximal active time during one PWM perion in microseconds as specified in the data sheet. Defaults to 2000 µs.
* `minAngle` -- integer, minimum value of the range used to control the servo<a href="#note1" id="note1ref"><sup>[1]</sup></a>. Defaults to 0.
* `maxAngle` -- integer, maximum value of the range used to control the servo. Defaults to 90.
* `maxSpeed` -- float, maximum speed at which the motor moves<a href="#note2" id="note2ref"><sup>[2]</sup></a>
* `initial` -- integer, position on the value range that the motor will be initialized with.
* `infoLED` -- String, ID of a specific led module that will then indicate if a user made changes<a href="#note3" id="note3ref"><sup>[3]</sup></a>

**1.**<a href="#note1ref" id="note1">↑</a> The value range (minAngle,maxAngle) can be chosen freely and adjusted to suit the purpose. For example a symmetric 90° range (-45,45) or a percent range (0,100) can be used.  
**2.**<a href="#note2ref" id="note2">↑</a> Speed limit does **not** apply to first initialization, where the motor moves as fast as possible. Unit of measurement is that of the value range per second.  
**3.**<a href="#note3ref" id="note3">↑</a> Defaults to an empty String, in which case no attempts to operate the LED will be made.

# Command Keys
* `move` -- integer, move the specified amount on the value range starting from the current position (relative)
* `moveTo` -- integer, move to the specified position on the value range (absolute)
* `binaryCtrl` -- boolean, move to lower end of value range if false and to upper end if true
* `hold` -- boolean, keep motor powered after movement if true

# Status
* `busy` -- boolean, true if the motor is currently moving to a new position
* `absolute` -- integer, current position of the motor on the value scale
* `relative` -- float, current position of the motor as percentage of the total range

# Events
* `busy` -- occurs when the motor starts moving
* `ready` -- occurs when the motor is done moving