# Description
Manages the state and operation of an output pin and reports changes to the server. Can be used to drive relays or MOSFETs, output power can be adjusted via PWM. Output is automatically turned off if connection is lost or a boundary violation is reported from a specified input module.

# Settings
| setting |  type | range |description|
|:-------:|:-----:|:-----:|:----------|
|   pin   |integer|  > 0  | number of the pin to apply the output voltage to ADD NOTE: not all available|
|   pwm   |boolean|   --  | if _false_ the output will be binary (relay), if _true_ the output power can be adjusted using an 8 bit unsigned integer (0 to 255)|
| channel |integer|  ≥ 0  | PWM channel<a href="#note1" id="note1ref"><sup>[1]</sup></a> of the ESP32 to use|
|frequency|integer|  > 0  | frequency (in Hz)<a href="#note2" id="note2ref"><sup>[2]</sup></a> to use for the PWM|
| infoLED | String|   --  | controlId of a LED, module will instruct LED to indicate if changes were made by a user<a href="#note3" id="note3ref"><sup>[3]</sup></a>|

1. <a href="#note1ref" id="note1">↑</a>PWM channel 0 and 1 must not be used if a camera module is present, otherwhise the camera will not function properly.  
2. <a href="#note2ref" id="note2">↑</a>Might not work with all frequencies and is highly dependend on a fast switching output (hardware). Make sure your output can follow the specified frequency.  
3. <a href="#note3ref" id="note3">↑</a>Defaults to an empty String, in which case no attempts to operate the LED will be made.

# Command Keys
|key|type|range|description|
|:----:|:-----:|:---:|:----------|
|pwm   |integer|(0, 255)  |adjust power level to the specified value<a href="#note4" id="note4ref"><sup>[4]</sup></a>|
|switch|boolean|    --    |switch output on if _true_ and off if _false_<a href="#note4"><sup>[4]</sup></a>|
|pulse |integer|(0, 65535)|turn on output for the specified time (in ms) -- turns off automatically after the time expired|^
|identify|integer|   > 0 |highlight the hardware by its LED<a href="#note5" id="note5ref"><sup>[5]</sup></a> for the specified time (in ms)|

4. <a href="#note4ref" id="note4">↑</a>if the output is specified for `pwm`, `switch` still takes effect: if a _non-zero pwm_ is set but the output is _switched off_, still no voltage is applied to the output. Likewise, if the output is _switched on_ and a _pwm of 0_ is set, no live voltage will be applied to the output.
5. <a href="#note5ref" id="note5">↑</a> `infoLED` must be assigned, otherwise no LED will light up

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