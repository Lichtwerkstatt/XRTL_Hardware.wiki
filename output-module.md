# Description
Manages the state and operation of an output pin and reports changes to the server. Can be used to drive relays or MOSFETs, output power can be adjusted via PWM. Output is automatically turned off if connection is lost or a boundary violation is reported from a specified input module.
# Settings
* `pin` -- pin number that the output will be controlled by
* `pwm` -- boolean, if false the output will be binary (relay), if true power output can be adjustet on an 8 bit scale (0 to 255)
* `channel` -- unsigned integer, PWM channel of the ESP32 if pwm is used<sup id="a1">[[1]](#f1)</sup>
* `frequency` -- unsigned integer, PWM frequency in Hz used for power control if pwm is used<sup id="a2">[[2]](#f2)</sup>
* `infoLED` -- String, ID of a specific led module that will then indicate if a user made changes<sup id="a3">[[3]](#f3)</sup>

<b id="f1">1.</b> PWM channel 0 and 1 must not be used if a camera module is present, otherwhise the camera will not function properly.

<b id="f2">2.</b> Only 1000, 5000, 8000 and 10000 Hz are permitted values. Make sure your output can follow the specified frequency.

<b id="f3">3.</b> Defaults to an empty String, in which case no attempts to operate the LED will be made.
# Command Keys
* `pwm` -- uint8, adjust powerlevel to the specified value. Output will only be switched on if switch is specified
* `switch` -- boolean, switch output on (true) or off (false). If PWM is active and set to 0, there still will be no active current.
* `pulse` -- uint16, turn on output for the specified time in milliseconds. Turns off automatically afterwards.
# Status
* `isOn` -- boolean, true if the output is currently turned on. `pwm` still applies, if applicable.
* `pwm` -- uint8, optional, only present for modules that do have PWM. Current power level of the module, only applied if `isOn` is true.

# Events
* `busy` -- occurs when pulse command is issued and the module is waiting for the specified time to pass
* `ready` -- occurs when a pulse command has been completed