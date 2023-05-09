# Description
Uses a specified input pin to continually aquire, convert and check the voltage applied. The input is averaged by default, with 500 to 1000 ms usually sufficient to cancel out noise on the ADC. Voltage values are delivered as double, this datatype is maintained through all conversions. Several conversion options are available, up to 16 conversions can be applied sequentially. The converted input can be checked for boundary violations, which will trigger an internal event that other modules can react on.

# Settings
* `averageTime` -- time in milliseconds that the input voltage will be averaged for
* `updateTime` -- update interval in milliseconds in case the converted value is streamed to the server
* `pin` -- input pin. Caution: ADC2 cannot be used if WiFi is enabled. Be aware of board limitations.
* `rangeChecking` -- determines whether boundaries for the converted value are checked.
* `deadMicroSeconds` -- time in microseconds that a range check will **_not_** occur for after an input event has been triggered
* `loBound` -- lower boundary of the value range, any lower value will cause the range check to trigger
* `hiBound` -- upper boundary of the value range, any higher value will cause the range check to trigger
* `isBinary` -- notifies the server if a hiBound trigger changes to a loBound trigger and vice versa, effectively turning it into a binary output

# Command Keys
* `averageTime` -- unsigned integer, set the averaging time in milliseconds
* `updateTime` -- unsinged integer, set the interval between datapoints reported to server when streaming values
* `stream` -- boolean, start streaming values to the server when true

# Status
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