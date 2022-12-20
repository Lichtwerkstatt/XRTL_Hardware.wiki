# Description
Uses the PWM controler of the ESP32 to drive a servo motor. Handles initialization and position control.
# Settings
* `pin` -- integer, output pin used for controling the servo.
* `frequency`-- unsigned integer, frequency of the PWM signal as specified in the servo data sheet. Defaults to 50 Hz.
* `minDuty` -- unsigned integer, minimal active time during one PWM period in microseconds as specified in the data sheet. Defaults to 1000 µs.
* `maxDuty` -- unsinged integer, maximal active time during one PWM perion in microseconds as specified in the data sheet. Defaults to 2000 µs.
* `minAngle` -- integer, minimum value of the range used to control the servo<sup id="a1">[[1]](#f1)</sup>. Defaults to 0.
* `maxAngle` -- integer, maximum value of the range used to control the servo. Defaults to 90.

<b id="f1">1.</b> The value range (minAngle,maxAngle) can be chosen freely and adjusted to suit the purpose. For example a symmetric 90° range (-45,45) or a percent range (0,100) can be used.[↩](#a1)
# Command Keys
* `move` -- integer, move the specified amount on the value range starting from the current position (relative)
* `moveTo` -- integer, move to the specified position on the value range (absolute)
* `binaryCtrl` -- boolean, move to lower end of value range if false and to upper end if true