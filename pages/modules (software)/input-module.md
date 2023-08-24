# Description
Uses a specified input pin to continually acquire, convert and monitor the voltage applied. The input is averaged by default, with 500 to 1000 ms usually sufficient to cancel out noise on the ADC. Voltage values are delivered as double, this datatype is maintained through all conversions. Several conversion options are available, up to 16 conversions can be applied sequentially. The converted input can be checked for boundary violations, which will trigger an internal event that other modules can react on.

# Settings
|     setting    |  type |default|range|description|
|:--------------:|:-----:|:-----:|:---:|:----------|
|   averageTime  |integer|    100| ≥ 0 |average interval (in ms) that the voltage will be averaged for|
|   updateTime   |integer|   1000| ≥ 0 |interval (in ms) between data points when streaming (converted) values to the server|
|      pin       |integer|     35| > 0 |number of the pin the voltage is applied to<a href="#note1" id="note1ref"><sup>[1]</sup></a>|
|  rangeChecking |boolean|_false_|  –  |module will check for boundary violations of the converted value if _true_|
|deadMicroSeconds|integer|1000000| ≥ 0 |time in microseconds that a range check will **not** occur for after a boundary violation was detected<a href="#note2" id="note2ref"><sup>[2]</sup></a>|
|     loBound    |integer|      0| – |lower boundary of the value range, lower values will trigger a boundary violation<a href="#note2"><sup>[2]</sup></a><sup>,</sup><a href="#note3" id="note3ref"><sup>[3]</sup></a>|
|     hiBound    |integer|   3300| – |higher boundary of the value range, higher values will trigger a boundary violation<a href="#note2"><sup>[2]</sup></a><sup>,</sup><a href="#note3"><sup>[3]</sup></a>|
|    isBinary    |boolean|_false_| – |if true a boundary violation will only be detected if the previous violation was of the opposite type<a href="#note2"><sup>[2]</sup></a>|

1. <a href="#note1ref" id="note1">↑</a>not available for all pins: ADC2 is cannot be used when WiFi is active. Check for the specific pinout of the board in use.
2. <a href="#note2ref" id="note2">↑</a>only available if `rangeChecking` is _true_. 
3. <a href="#note3ref" id="note3">↑</a>behavior changes depending on `deadMicroSeconds` and `isBinary`.

# Command Keys

|    key    |  type |range|description|
|:---------:|:-----:|:---:|:----------|
| getStatus |boolean| – | send the current status if _true_|
|averageTime|integer| ≥ 0 | set the averaging time to the specified value (in ms)|
| updateTime|integer| ≥ 0 | set the update interval to the specified value (in ms)|
|   stream  |boolean| – | start streaming value to the server if _true_ or stop when _false_|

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

# Events
* `input trigger low` – issued when a value (after conversion) lower than `loBound` is measured. Event does not occur if `rangeChecking` is _false_, an input event already occurred within the time defined by `deadMicroSeconds` or if `isBinary` is _true_ and the output was low before 
* `input trigger high` – issued when a value (after conversion) lower than `hiBound` is measured. Event does not occur if `rangeChecking` is _false_, an input event already occurred within the time defined by `deadMicroSeconds` or if `isBinary` is _true_ and the output was high before

# Conversions
Several conversion modules to convert the voltage to a different value are available. Conversions will be carried out in the order they are entered. Available conversions:

<div align=center>

|# |conversion                                                     |
|-:|:--------------------------------------------------------------|
|0 |[Thermistor (NTC)](#thermistor)                                |
|1 |[Resistance by voltage divider](#resistance-by-voltage-divider)|
|2 |[Voltage by voltage divider](#voltage-by-voltage-divider)      |
|3 |[Map](#map)                                                    |
|4 |[Offset](#offset)                                              |
|5 |[Multiplication](#multiplication)                              |

</div>

## Thermistor
A measured resistance of a [Thermistor (NTC)](https://en.wikipedia.org/wiki/Thermistor) is converted into a temperature. Known parameters of the NTC need to be provided.
* `tempNormal` – normal temperature at which the normal resistance of the NTC was measured. Unit of measurement must be same as for beta and relative to absolute zero. Output unit is determined by this (use Kelvin ... or Rankine if you absolutely must use Fahrenheit).
* `resNormal` – normal resistance of the NTC at normal temperature. Unit of measurement must be same as for the input resistance.
* `beta` – beta value of the NTC. Unit of measurement must match that of the normal temperature.

## Resistance by voltage divider
A simple voltage divider is used to calculate the (variable) resistance connected to the input. Reference for applied voltage as well as a known resistor are needed.
* `refVoltage` – voltage in applied to the voltage divider. Unit of measurement must match input value (without conversion: mV)
* `refResistor` – resistance of the reference resistor. Unit of measurement determines output unit (example: 10 kΩ -> output in kΩ)

## Voltage by voltage divider
A simple voltage divider with two known resistors is used to break down a larger voltage to a smaller value. The smaller value is measured and converted to the (reconstructed) original voltage.
* `refOne` – resistance of the first resistor of the voltage divider. Unit of measurement must match with `refTwo`.
* `refTwo` – resistance of the second resistor of the voltage divider, measured voltage is the voltage drop over this resistor. Unit of measurement must match `refOne`.

## Map
Linear conversion of the input value from a specified input range (inMin,inMax) to a specified output range (outMin,outMax).
* `inMin` – minimal value of the input range. Unit of measurement must match inMax and the input value. This value must not be subceeded.
* `inMax` – maximal value of the input range. Unit of measurement must match inMin and the input value. This value must not be exceeded.
* `outMin` – minimal value of the output range. Unit of measurement must match outMax. This value will not be subceeded for the given input range.
* `outMax` – maximal value of the output range. Unit of measurement must match inMax. This value will not be exceeded for the given input range.

## Offset
Add a specified offset (positive or negative) to the input value.
* `offsetValue` – value added to the input. Positive and negative values possible. Unit of measurement must match input. 

## Multiplication
Multiply the input with a specified value.
* `multiplicator` – value that the input gets multiplied with. Be aware that the unit of measurement will change unless this value is unitless.