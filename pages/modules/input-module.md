# Description
Uses a specified input pin to continually aquire, convert and check the voltage applied. The input is averaged by default, with 500 to 1000 ms usually sufficient to cancel out noise on the ADC. Voltage values are delivered as double, this datatype is maintained through all conversions. Several conversion options are available, up to 16 conversions can be applied sequentially. The converted input can be checked for boundary violations, which will trigger an internal event that other modules can react on.

# Settings
|      name      |  type |range|description|
|:--------------:|:-----:|:---:|:----------|
|   averageTime  |integer| > 0 |average interval (in ms) that the voltage will be averaged for|
|   updateTime   |integer| > 0 |interval (in ms) between datapoints when streaming (converted) values to the server|
|      pin       |integer| > 0 |number of the pin the voltage is supposed to be measured on<a href="#note1" id="note1ref"><sup>[1]</sup></a>|
|  rangeChecking |boolean|  -- |module will check for boundary violations of the converted value if _true_|
|deadMicroSeconds|integer| > 0 |time in microseconds tha a range check will **not** accur for after a boundary violation was detected|
|     loBound    |integer| > 0 |lower boundary of the value range, lower values will trigger a boundary violation<a href="#note2" id="note2ref"><sup>[2]</sup></a>|
|     hiBound    |integer| > 0 |higher boundary of the value range, higher values will trigger a boundary violation<a href="#note2"><sup>[2]</sup></a>|
|    isBinary    |boolean|  -- |if true a boundary violation will only be detected if the previous violation was of the opposite type|

**1.**<a href="#note1ref" id="note1">↑</a> not available for all pins: ADC2 is cannot be used when WiFi is active. Check for the specific pinout of the board in use.  
**2.**<a href="#note2ref" id="note2">↑</a> boundary violations will not occur if `rangeChecking` is _false_ or if a violation already occured within the time frame of `deadMicroSeconds`. Additionally, if `isBinary` is _true_, a violation will not occur if the same boundary was violated last (i.e. a high boundary will only be recognized if the last violation was a low boundary and vice versa) -- it will effectively turn the input into a binary.

# Command Keys

|    key    |  type |range|description|
|:---------:|:-----:|:---:|:----------|
|averageTime|integer| > 0 | set the averaging time to the specified value (in ms)|
| updateTime|integer| > 0 | set the update interval to the specified value (in ms)|
|   stream  |boolean|  -- | start streaming value to the server if _true_ or stop when _false_|

# Status
```json
"controlId":"thermistor",
"status":
{
    "averageTime":1000,
    "updateTime":2000,
    "stream":true,
    "inputState":22.35
}
```
Note that inputState always holds the last converted value, unless `isBinary` is _true_. In that case, _false_ will be reported if the last boundary violation was for the lower boundary instead (and _true_ if it was for the upper boundary).
* `averageTime` -- unsigned integer, timespan that the voltage values are averaged for in milliseconds 
* `updateTime` -- unsigned integer, interval between two datapoints being sent to the server
* `stream` -- boolean, device is currently streaming values to the server if true
* `inputState` -- boolean, false if the current value subceeds the lower input bound and true if it superceeds the current upper input bound. initilized as true. Only available if `isBinary` is _true_
* `inputState` -- float, last (converted) value that has been read. Only available if `isBinary` is _false_

# Events
* `input trigger low` -- issued when a value (after conversion) lower than `loBound` is measured. Event does not occure if `rangeChecking` is _false_, an input event already occured within the time defined by `deadMicroSeconds` or if `isBinary` is _true_ and the output was low before 
* `input trigger high` -- issued when a value (after conversion) lower than `hiBound` is measured. Event does not occure if `rangeChecking` is _false_, an input event already occured within the time defined by `deadMicroSeconds` or if `isBinary` is _true_ and the output was high before

# Conversions
Several conversion modules to convert the voltage to a different value are available. Conversions will be carried out in the order they are entered. Available conversions:
* [Resistance by voltage divider](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/input-module#resistance-by-voltage-divider)
* [Thermistor (NTC)](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/input-module#thermistor)
* [Map](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/input-module#map)
* [Offset](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/input-module#offset)
* [Multiplication](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/input-module#multiplication)

## Resistance by voltage divider
A simple voltage divider is used to calculate the (variable) resistance connected to the input. Reference for applied voltage as well as a known resistor are needed.
* `refVoltage` -- voltage in applied to the voltage divider. Unit of measurement must match input value (without conversion: mV)
* `refResistor` -- resistance of the reference resistor. Unit of measurement determines output unit (example: 10 kΩ -> output in kΩ)

## Thermistor
A measured resistance of a Thermistor (NTC) is converted into a temperature. Known parameters of the NTC need to be provided.
* `tempNormal` -- normal temperature at which the normal resistance of the NTC was measured. Unit of measurement must be same as for beta and relative to absolute zero. Output unit is determined by this (use Kelvin or Rankine).
* `resNormal` -- normal resistance of the NTC at normal temperature. Unit of measurement must be same as for the input resistance.
* `beta` -- beta value of the NTC. Unit of measurement must match that of the normal temperature.

## Map
Linear conversion of the input value from a specified input range (inMin,inMax) to a specified output range (outMin,outMax).
* `inMin` -- minimal value of the input range. Unit of measurement must match inMax and the input value. This value must not be subceeded.
* `inMax` -- maximal value of the input range. Unit of measurement must match inMin and the input value. This value must not be exceeded.
* `outMin` -- minimal value of the output range. Unit of measurement must match outMax. This value will not be subceeded for the given input range.
* `outMax` -- maximal value of the output range. Unit of measurement must match inMax. This value will not be exceeded for the given input range.

## Offset
Add a specified offset (positive or negative) to the input value.
* `offsetValue` -- value added to the input. Positive and negative values possible. Unit of measurement must match input. 

## Multiplication
Multiply the input with a specified value.
* `multiplicator` -- value that the input gets multiplied with. Be aware that the unit of measurement will change unless this value is unitless.