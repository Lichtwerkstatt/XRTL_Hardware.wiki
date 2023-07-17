# Prepare Serial Interface
Many times USB communication with an ESP32 dev board out of the box is not possible, as the interface chip used on the boards needs specialized drivers. To be able to program the Boards, those drivers must be installed first:
* Identify the USB interface chip used on your board. It is often located near the USB port and has the type written onto it, for example `SILABS CP2102`
* Check the manufacturer for drivers ([example](https://www.silabs.com/interface/usb-bridges/classic/device.cp2102?tab=softwareandtools))
* Download and install the drivers
* If necessary, reboot the computer and/or reconnect the board
* Check if interface works as intended, for example using the [Arduino IDE](https://www.arduino.cc/en/software)

# Flash Firmware
* Get the <a id="downloadTool" href="https://www.espressif.com/en/support/download/other-tools">`Flash Download Tool`</a> from espressif
* Download the binary file from the [repository](https://github.com/Lichtwerkstatt/XRTL_Hardware/tree/main/firmware/merged_binaries) for your device (most likely: `esp32dev.bin`)
* Unzip and start the flash tool
* Select `ESP32` as ChipType and press `OK`
<div align = center>

![screenshot flash init](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/FlashType.png)

</div>

* Press `...`, navigate to and select the downloaded binary
* Select the binary for upload and use `0x0` as target offset
* Check `DoNotChgBin`
* Select correct COM port and set BAUD rate to 460800
<div align = center>

![screenshot flash settings](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/FlashFirmware.png)

</div>

* Click `START` and wait for the upload to finish
<div align = center>

![screenshot flash finished](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/FlashFinished.png)

</div>

# Edit Settings
Once the Firmware is uploaded, changes can be made either using the [serial interface](#enter-settings-using-serial-interface) (recommended) or flashing an additional [settings file](#manually-create-and-upload-settings-file).

## Enter Settings Using Serial Interface
* Open an Instance to the Serial Interface (for example using the Arduino IDE or platformIO)
    * make sure the correct `COM`port is selected
    * set BAUD rate to 115200
* Send the text `setup` over the serial interface (line must terminate with \n)
* The board stops all operation and goes into setup mode
<div align=center><picture>

<source media="(prefers-color-scheme: dark)" srcset="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/setup_start.png">
<img alt="screenshot starting setup" src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/setup_start_arduino.png">

</div></picture>

* Follow the instructions to add, delete, swap or edit modules
* Each action comes with a set of available options that are always printed on the serial monitor
* Send the letter or number of the setting you wish to access over the serial monitor (line must terminate with \n)
<div align=center><picture align=center>

<source media="(prefers-color-scheme: dark)" srcset="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/setup_stepper.png">
<img alt="screenshot stepper setup" src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/setup_stepper_arduino.png">

</div></picture>

* For some modules like `input` and `macro` as well as for `internal events` additional settings are available
<div align=center><picture>

<source media="(prefers-color-scheme: dark)" srcset="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/setup_thermistor.png">
<img alt="screenshot input setup" src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/setup_thermistor_arduino.png">

</div></picture>

* After finishing your changes return to the starting menu (where the modules get listed)
<div align=center><picture>

<source media="(prefers-color-scheme: dark)" srcset="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/setup_return.png">
<img alt="screenshot return to menu" src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/setup_return_arduino.png">
</div></picture>

* type and send `r` to restart the device
<div align=center><picture>

<source media="(prefers-color-scheme: dark)" srcset="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/setup_return_prompt.png">
<img alt="screenshot setup restart" src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/setup_return_prompt_arduino.png">

</div></picture>

* The device restarts and starts sending numerous messages via the serial interface, detailing the function of the modules
<div align=center><picture>

<source media="(prefers-color-scheme: dark)" srcset="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/setup_return_success.png">
<img alt="screenshot setup success" src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/setup_return_success_arduino.png">

</div></picture>

## Manually Create and Upload Settings File
* Download the latest release of [mklittlefs](https://github.com/earlephilhower/mklittlefs)
* Unzip and transfer the `mklittlefs` executable to the location you want to create the settings file
* Create a new folder "data" in the same location
* Create a new text file `data/settings.txt`
* Open the text file and copy all [settings](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/Settings) in JSON format
* Save the text file and open a `command prompt`
* Navigate to the location of your `mklittlefs` executable (using `cd`)
* Copy, paste and execute the command:
``` 
mklittlefs -b 4096 -p 256 -s 16384 -c ./data settings.bin
```
* If successful, a new file `settings.bin` has been created in the same location
* Open the `flash download tool` as described in <a href="#downloadTool">↑Flash Firmware</a>
* Press `...` and navigate to the new `settings.bin`
* Select the binary for upload and use `0x3D0000` as target offset
* Upload the file using the same upload settings as in <a href="#downloadTool">↑Flash Firmware</a>