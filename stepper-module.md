# Description
Manages, drives and tracks the position of a 4 phase stepper motor.
# Settings
* `pin[4]` -- output pins used to control the stepper. For a 28BYJ-48 stepper the following two pin configurations are recommended:

<div align="center">

|pin  | 1<sup>st</sup> | 2<sup>nd</sup> |
|:---:|      :---:     |      :---:     |
|[0]  |       19       |        4       |
|[1]  |       22       |       17       |
|[2]  |       21       |       16       |
|[3]  |       23       |       18       |

</div>

# Command Keys
* `move` -- integer, move the specified amount on the value range starting from the current position (relative)
* `moveTo` -- integer, move to the specified position on the value range (absolute)
* `binaryCtrl` -- boolean, move to lower end of value range if false and to upper end if true