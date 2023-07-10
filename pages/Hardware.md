Different pieces of hardware like servo motors, stepper motors or relays are handled very differently and therefore need special attention on how to connect them to the ESP32 microcontroller. We recommend using a connection PCB to reduce possible sources of errors and improve the adaptability of the setups.
# Module Hardware Requirements
<div align=center>

|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/core.svg" height="30vh">  |  Name |                                    Pay Attention to                                               |
|:--------------------------------------------------------------------------------------------:|:-----:|:---------------------------------------------------------------------------------------------|
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/camera.svg" height="25vh"> |camera |specific dev board, additional hardware for programming needed, power supply, antenna, modification of focal plane|
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/led.svg" height="30vh">    |infoLED|NeoPixel LED(s), power supply, pin limitations|
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/input.svg" height="25vh">  |input  |voltage levels, measurement requirements, pin limitations|
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/macro.svg" height="25vh">  |macro  |--|
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/output.svg" height="25vh"> |output |voltage and current, pin limitations|
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/servo.svg" height="25vh">  |servo  |power supply, pin limitations|
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/socket.svg" height="30vh"> |socket |--|
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/stepper.svg" height="25vh">|stepper|power supply, pin limitations|
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/wifi.svg" height="25vh">|wifi|available network|

</div>

# Connection PCB
The connection PCB provides connectors that the supply voltage and ground are automatically routed to and makes sure suitable pins of the ESP32 are used for the specific tasks. They exclusively use THT components, enabling soldering in most setups.

**Although safety was a core consideration, we do not guarantee suitability in all environments and setups, especially (but not limited to) controling higher voltages or power levels. Supervision by experienced personell is highly recommended.**