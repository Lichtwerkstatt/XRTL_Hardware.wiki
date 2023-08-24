# Description
Manages, drives and tracks the position of a 4 phase stepper motor. Essentially a wrapper for [AccelStepper](https://github.com/waspinator/AccelStepper), but so far only supporting 4 phase motors.

# Settings
|  name  |  type |default|range|description|
|:------:|:-----:|:-----:|:---:|:----------|
| accell |integer|   500 | > 0 | acceleration of the motor in steps/s<sup>2</sup>|
|  speed |integer|   500 | > 0 | maximum speed of the motor in steps/s|
|position|integer|     0 | – | current position of the motor in steps|
| minimum|integer|-10000 | – | lower end of the step range, the motor will not go lower than this<a href="#note1" id="note1ref"><sup>[1]</sup></a>|
| maximum|integer| 10000 | – | upper end of the step range, the motor will not go higher than this<a href="#note1"><sup>[1]</sup></a>|
| initial|integer|     0 | – | number of steps driven on initialization. Does **not** respect step range limits. Sets position to minimum if < 0 and to maximum if > 0. No effect if = 0.|
| infoLED| String|   ""  | – | controlId of a led module. Module will instruct led to indicate if a user made changes<a href="#note2" id="note2ref"><sup>[2]</sup></a>|
| pin[4] |integer|19<br>22<br>21<br>23| > 0 | output pins used to control the stepper motor <a href="#note3" id="note3ref"><sup>[3]</sup></a>|

1. <a id="note1" href="#note1ref">↑</a>The only exemption to this is the initialization of the motor, where the limits are ignored. This can be used to drive the motor against a physical barrier for a quick and dirty "calibration"  
2. <a id="note2" href="#note2ref"><b>↑</b></a>Defaults to an empty String, in which case no attempts to operate the LED will be made.  
3. <a id ="note3" href="#note3ref">↑</a>For a 28BYJ-48 stepper one of the following two pin configurations are recommended:
<div align=center>

| pin#|    stepper1    |    stepper2    |
|:---:|      :---:     |      :---:     |
|  1  |       19       |        4       |
|  2  |       22       |       17       |
|  3  |       21       |       16       |
|  4  |       23       |       18       |

</div>

# Command Keys
|    key   |  type |range|description|
|:--------:|:-----:|:---:|:----------|
|   move   |integer| – | drive the specified amount of steps relative from the current position|
|  moveTo  |integer| – | drive to the specified position on the step range (absolute position)|
|binaryCtrl|boolean| – | move minimum of step range if _false_ and to maximum if _true_|
|   hold   |boolean| – | keep motor coils powered after movement if _true_|
|identify|integer| > 0 |highlight the hardware by its LED<a href="#note4" id="note4ref"><sup>[4]</sup></a> for the specified time (in ms)|

4. <a href="#note4ref" id="note4">↑</a> `infoLED` must be assigned, otherwise no LED will light up

# Status
```json
"controlId":"top",
"status":
{
    "busy":"true",
    "absolute":0,
    "relative":50
}
```
* `busy` – boolean, true if the motor is currently moving to a new position
* `absolute` – integer, current position of the motor in steps
* `relative` – float, current position of the motor as percentage of the total range

# Events
* `busy` – emitted when the module is starting to move a motor
* `ready` – emitted when the target position has been reached