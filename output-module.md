# Description
Manages the state and operation of an output pin and reports changes to the server. Can be used to drive relays or MOSFETs, output power can be adjusted via PWM. Output is automatically turned off if connection is lost or a boundary violation is reported from a specified input module.
# Settings
* `pin` -- pin number that the output will be controlled by
* `pwm` -- boolean, if false the output will be binary (relay), if true power output can be adjustet on an 8 bit scale (0 to 255)
* `channel` -- unsigned integer, PWM channel of the ESP32 if pwm is used
* `frequency` -- unsigned integer, PWM frequency used for power control if pwm is used
* `guardedModule` -- String, ID of a specific input module that will automatically turn off the output if a boundary violation is detected
# Command Keys
* `pwm` -- uint8, adjust powerlevel to the specified value. Output will only be switched on if switch is specified
* `switch` -- boolean, switch output on (true) or off (false). If PWM is active and set to 0, there still will be no active current.
* `pulse` -- uint16, turn on output for the specified time in milliseconds. Turns off automatically afterwards.