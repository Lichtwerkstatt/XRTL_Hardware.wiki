# Description
Manages the state and operation of an output pin and reports changes to the server. Can be used to drive relays or MOSFETs, output power can be adjusted via PWM. Output is automatically turned off if connection is lost or a boundary violation is reported from a specified input module.

# Settings
| setting |  type | range |description|
|:-------:|:-----:|:-----:|:----------|
|   pin   |integer|  > 0  | number of the pin to apply the output voltage to ADD NOTE: not all available|
|   pwm   |boolean|   --  | if _false_ the output will be binary (relay), if _true_ the output power can be adjusted using an 8 bit unsigned integer (0 to 255)|
| channel |integer|  ≥ 0  | PWM channel of the ESP32 to use|
|frequency|integer|  > 0  | frequency (in Hz) to use for the PWM|
| infoLED | String|   --  | controlId of a LED, module will instruct LED to indicate if changes were made by a user|

* `pin` -- pin number that the output will be controlled by
* `pwm` -- boolean, if false the output will be binary (relay), if true power output can be adjustet on an 8 bit scale (0 to 255)
* `channel` -- unsigned integer, PWM channel of the ESP32 if pwm is used<a href="#note1" id="note1ref"><sup>[1]</sup></a>
* `frequency` -- unsigned integer, PWM frequency in Hz used for power control if pwm is used<a href="#note2" id="note2ref"><sup>[2]</sup></a>
* `infoLED` -- String, ID of a specific led module that will then indicate if a user made changes<a href="#note3" id="note3ref"><sup>[3]</sup></a>

**1.**<a href="#note1ref" id="note1">↑</a> PWM channel 0 and 1 must not be used if a camera module is present, otherwhise the camera will not function properly.  
**2.**<a href="#note2ref" id="note2">↑</a> Only 1000, 5000, 8000 and 10000 Hz are permitted values. Make sure your output can follow the specified frequency.  
**3.**<a href="#note3ref" id="note3">↑</a> Defaults to an empty String, in which case no attempts to operate the LED will be made.

# Command Keys
* `pwm` -- uint8, adjust powerlevel to the specified value. Output will only be switched on if switch is specified
* `switch` -- boolean, switch output on (true) or off (false). If PWM is active and set to 0, there still will be no active current.
* `pulse` -- uint16, turn on output for the specified time in milliseconds. Turns off automatically afterwards.

# Status
```json
"controlId":"heater",
"status":
{
    "isOn":true,
    "pwm":255
}
```

* `isOn` -- boolean, true if the output is currently turned on. `pwm` still applies, if available.
* `pwm` -- uint8, optional, only present for modules that do have PWM. Current power level of the module, only applied if `isOn` is true.

# Events
* `busy` -- occurs when pulse command is issued and the module is waiting for the specified time to pass
* `ready` -- occurs when a pulse command has been completed