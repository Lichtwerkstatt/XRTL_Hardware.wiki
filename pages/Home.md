Welcome to the XR Twin Lab wiki, where you can find everything concerning the physical side of our twin lab setups.

# General
XRTL strives to make standard optical lab equipment like mirrors and lasers remote controllable by adding cheap electronics including actuators, sensors and cameras. We provide 3D-printable attachments that allow to secure the electronics to the equipment without permanently altering it. The components are capable to communicate their current state and any changes with a remote server using `socket.io`.

We chose espressifs `ESP32` family to act as the bridge between the physical and virtual world in our setups, as those microcontrollers are comparably cheap, powerful and easy to use due to the widespread availability of dev boards. The dev boards are very flexible and offer a large number of input and output pins, a variable number of different actuators and sensors might therefore be connected to each individual microcontroller depending on the setup. To accomodate this variability, this project is organized in modules that can be dynamically added to an individual dev board.

Setting up a specific component poses two particular challenges: 
1. installing the necessary hardware including power supplies and wiring
2. configuring the firmware

```mermaid
stateDiagram-v2
    direction LR

    state KM100 {
        state modules1 {
            direction LR
            KM100_stepper1
            KM100_stepper2
        }
    }

    KM100 --> server: status
    server --> KM100: command
    
    state server {
        direction LR
        socket.io
        app
    }

    state laser {
        state laser_modules {
            direction LR
            laser_stepper1
            laser_stepper2
            laser_relay
        }
    }

    laser --> server: status
    server --> laser: command
```

# Modules
<div align=center>

|                                                                                             |  Name |                                    Description                                               |
|:-------------------------------------------------------------------------------------------:|:-----:|:---------------------------------------------------------------------------------------------|
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/camera.svg" width="100%"> |camera |stream camera images to the server                                                            |
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/led.svg" width="100%">    |infoLED|simple display device indicating information like connection status or active movement        |
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/input.svg" width="100%">  |input  |read and convert voltages, monitor and relay values                                           |
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/macro.svg" width="100%">  |macro  |group other modules by defining more complex states and executing several instructions at once|
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/output.svg" width="100%"> |output |switch a voltage to control actuators directly or by PWM                                      |
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/servo.svg" width="100%">  |servo  |manage position, speed and power state of a servo motor                                       |
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/socket.svg" width="100%"> |socket |establish connection to the socket server, send and receive events                            |
|<img src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/svg/stepper.svg" width="100%">|stepper|manage position, speed and power state of a stepper motor                                     |

</div>

# Installing the Hardware

# Firmware
A short guide on how to set up an ESP32 with the firmware can be found [here](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/getting-started). Once the Firmware is installed, changes to the configuration can be made via the serial interface. This includes adding, deleting or changing the settings of modules.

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