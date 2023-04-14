# Description
Manages, drives and tracks the position of a 4 phase stepper motor.
# Settings
* `accell` -- unsigned integer, accelleration of the motor in steps/s<sup>2</sup>
* `speed` -- unsigned integer, maximal speed of the motor in steps/s
* `position` -- integer, current position of the motor
* `minimum` -- integer, lower end of the step range. Motor will not go lower than this<sup id="a1">[[1]](#f1)</sup>
* `maximum` -- integer, upper end of the step range. Motor will not go higher than this<sup>[[1]](#f1)</sup>
* `initial` -- integer, number of steps driven on initialization. Does **_not_** respect step range limits. After initialization, position is set to minimum if this is < 0 and to maximum if this is > 0
* `infoLED` -- String, ID of a specific led module that will then indicate if a user made changes<sup id="a3">[[2]](#f2)</sup>
* `pin[4]` -- output pins used to control the stepper. For a 28BYJ-48 stepper the following two pin configurations are recommended:

<div align="center">

|pin  | 1<sup>st</sup> | 2<sup>nd</sup> |
|:---:|      :---:     |      :---:     |
|[0]  |       19       |        4       |
|[1]  |       22       |       17       |
|[2]  |       21       |       16       |
|[3]  |       23       |       18       |

</div>

<b id="f1">1.</b> The only excemption to this is the initialization of the motor, where the limits are ignored. This can be used to drive the motor against a physical barrier for a quick and dirty "calibration"[↩](#a1)

<b id="f2">2.</b> Defaults to an empty String, in which case no attempts to operate the LED will be made.[↩](#a2)

# Command Keys
* `move` -- integer, move the specified amount on the value range starting from the current position (relative)
* `moveTo` -- integer, move to the specified position on the value range (absolute)
* `binaryCtrl` -- boolean, move to lower end of value range if false and to upper end if true
* `hold` -- boolean, keep motor powered after movements if true
# Status
* `busy` -- boolean, true if the motor is currently moving to a new position
* `absolute` -- integer, current position of the motor in steps
* `relative` -- float, current position of the motor as percentage of the total range