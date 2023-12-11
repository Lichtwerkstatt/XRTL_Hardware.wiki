# Description
Uses the PWM controler of the ESP32 to drive a servo motor. Handles initialization, position control and speed limitation.

# Settings
| setting |  type |default|        range       |description|
|:-------:|:-----:|:-----:|:------------------:|:----------|
|   pin   |integer|   25  |         > 0        | number of the pin connected to the control input of the servo|
|frequency|integer|   50  |         > 0        | frequency (in $\text{Hz}$) of the PWM signal for the servo|
|channel  |integer|    3  |      (0, 15)       | channel of the `ESP32` pwm controller <a href="#note1" id="note1ref"><sup>[1]</sup></a>|
| minDuty |integer| 1000  |         ≥ 0        | minimum duty time (in µs) per PWM cycle|
| maxDuty |integer| 2000  |         > 0        | maximum duty time (in µs) per PWM cycle|
| minAngle|float  |  0.0  |         –        | minimum of the range used to control the servo<a href="#note2" id="note2ref"><sup>[2]</sup></a>|
| maxAngle|float  | 90.0  |         –        | maximum of the range used to control the servo<a href="#note2"><sup>[2]</sup></a>|
| maxSpeed| float |  0.0  |         ≥ 0        | maximum speed at which the motor moves from one position to the next<a href="#note3" id="note3ref"><sup>[3]</sup></a>|
| initial |float  |  0.0  |(minAngle, maxAngle)| position on the value range that the motor will drive to on initialization|
| infoLED | String|   ""  |         –        | ID of an LED, module will attempt to send commands to the LED to indicate when changes have been made by a user<a href="#note4" id="note4ref"><sup>[4]</sup></a>|

1. <a href="#note1ref" id="note1">↑</a>Some PWM channels might be in use by other hardware: Do not use channels 0 and 1 if a [camera module](camera-module) is present on the same `ESP32`. When attaching more than one pin to a channel, both pins will deliver the same signal.
2. <a href="#note2ref" id="note2">↑</a>The value range (minAngle,maxAngle) can be chosen freely and adjusted to suit the purpose. For example a symmetric 90° range (-45,45) or a percent range (0,100) can be used.  
3. <a href="#note3ref" id="note3">↑</a>Speed limit does **not** apply to first initialization, where the motor moves as fast as possible. Unit of measurement is that of the value range per second. Value of 0 means as fast as possible.  
4. <a href="#note4ref" id="note4">↑</a>Defaults to an empty String, in which case no attempts to operate the LED will be made.

# Command Keys
|    key   |  type |        range       |description|
|:--------:|:-----:|:------------------:|:----------|
|   move   |integer|         –        | move the specified distance on the value range starting from the current position|
|  moveTo  |integer|(minAngle, maxAngle)| move to the specified position on the value range (absolute position)|
|binaryCtrl|boolean|         –        | move to minAngle if _false_ and to maxAngle if _true_|
|   hold   |  hold |         –        | keep motor powered after movement if _true_|
|identify|integer|> 0| highlight the hardware by its LED<a href="#note4" id="note4ref"><sup>[4]</sup></a> for the specified time (in ms)|

4. <a href="#note4ref" id="note4">↑</a> `infoLED` must be assigned, otherwise no LED will light up

# Status
```json
"controlId":"pinhole",
"status":
{
    "busy":false,
    "absolute":90,
    "relative":100
}
```
* `busy` – boolean, true if the motor is currently moving to a new position
* `absolute` – integer, current position of the motor on the value scale
* `relative` – float, current position of the motor as percentage of the total range

# Events
* `busy` – occurs when the motor starts moving
* `ready` – occurs when the motor is done moving