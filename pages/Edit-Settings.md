# Edit Settings
Once the Firmware is uploaded, changes can be made either using the [serial interface](#enter-settings-using-serial-interface) (recommended) or flashing an additional [settings file](#manually-create-and-upload-settings-file).

## Enter Settings Using Serial Interface
* Open an Instance to the Serial Interface (for example using the Arduino IDE or platformIO)
    * make sure the correct `COM`port is selected
    * set BAUD rate to 115200
* Send the text `setup` over the serial interface (for everyone not using the arduino IDE: line must terminate with `\n`)
* The board stops all operation and goes into setup mode
<div align=center><picture>

<source media="(prefers-color-scheme: dark)" srcset="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/setup_start.png">
<img alt="screenshot starting setup" src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/setup_start_arduino.png">

</div></picture>

* Follow the instructions to add, delete, swap or edit modules
* Each action comes with a set of available options that are always printed on the serial monitor
* Send the letter or number of the setting you wish to access over the serial monitor (line must terminate with `\n`)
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

* The device restarts and sends numerous messages via the serial interface, detailing the function of the modules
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
* Open the `flash download tool` as described in [Flash Firmware](Flashing-Firmware#flash-firmware)
* Press `...` and navigate to the new `settings.bin`
* Select the binary for upload and choose the appropriate offset:
    * standard for a dev board is `0x290000`
    * standard for a camera board is `0x310000`
    * if you are using other boards or partition schemes, refer to the [partition tables](https://github.com/espressif/arduino-esp32/tree/master/tools/partitions) to find the offset for the `spiffs` section
* Upload the file using the same upload settings as in [Flash Firmware](Flashing-Firmware#flash-firmware)