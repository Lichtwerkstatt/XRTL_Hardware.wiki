Welcome to the XR Twin Lab wiki, where you can find everything concerning the physical side of our twin lab setups.

# General
XRTL strives to make standard optical lab equipment like mirrors and lasers remote controllable by adding cheap electronics including actuators, sensors and cameras. We provide 3D-printable attachments that allow to secure the electronics to the equipment without permanently altering it. The components are capable to communicate their current state and any changes with a remote server using `socket.io`.

```mermaid
graph LR
    hardware(hardware)
    ESP32(ESP32)
    server[server]

    ESP32 -- controls --> hardware
    hardware -- reads --> ESP32
    ESP32 -- status --> server[server]
    ESP32 <-- command --> server
```

We chose espressifs `ESP32` family to act as the bridge between the physical and virtual world in our setups, as those microcontrollers are comparably cheap, powerful and easy to use due to the widespread availability of dev boards. The dev boards are very flexible and offer a large number of input and output pins, a variable number of different actuators and sensors might therefore be connected to each individual microcontroller depending on the setup. To accomodate this variability, this project is organized in modules that can be dynamically added to an individual dev board.

Setting up a specific component poses two particular challenges: 
1. installing the necessary hardware including power supplies and wiring
2. configuring the firmware
```mermaid
graph LR
    subgraph hardware
    direction TB
        voltage((voltage))
        relay((relay))
    end 

    subgraph ESP32
    direction TB
        module1(input module)
        module2(output module)

        module1 <--> |internal events| module2
    end

    module1 .-> |reads| voltage
    module2 .-> |controls| relay

    subgraph serverGraph [server]
        server[socket.io]
    end

    module1 & module2 <-- command/status --> server
```
# Modules
<div align=center>

|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/core.svg" height="30vh">  |  Name |                                    Description                                               |
|:--------------------------------------------------------------------------------------------:|:-----:|:---------------------------------------------------------------------------------------------|
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/camera.svg" height="25vh"> |camera |stream camera images to the server                                                            |
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/led.svg" height="30vh">    |infoLED|simple display device indicating information like connection status or active movement        |
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/input.svg" height="25vh">  |input  |read and convert voltages, monitor and relay values                                           |
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/macro.svg" height="25vh">  |macro  |group other modules by defining more complex states and executing several instructions at once|
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/output.svg" height="25vh"> |output |switch a voltage to control actuators directly or by PWM                                      |
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/servo.svg" height="25vh">  |servo  |manage position, speed and power state of a servo motor                                       |
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/socket.svg" height="30vh"> |socket |establish connection to the socket server, send and receive events                           |
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/stepper.svg" height="25vh">|stepper|manage position, speed and power state of a stepper motor                                     |

</div>

# Installing the Hardware

# Firmware
A short guide on how to set up an ESP32 with the firmware can be found in our [guide section](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/getting-started). Once the Firmware is installed, changes to the configuration can be made via the serial interface. This includes adding, deleting or changing the settings of modules.

The firmware is organized in modules that can be dynamically added and removed from the ESP32 using the serial interface. The modules can communicate internally via an event structure and externally via socket.io, organized by a core module handling all interactions.
Currently the following modules are available:
* [wifi](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/WiFi-module)
* [socket.io](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/socket.io-module)
* [infoLED](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/infoLED-module)
* [input](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/input-module)
* [output](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/output-module)
* [camera](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/camera-module)
* [stepper motor](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/stepper-module)
* [servo motor](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/servo-module)
* [macro](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/macro-module)