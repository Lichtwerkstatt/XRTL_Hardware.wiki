# Prepare Serial Interface
Often the USB communication with an ESP32 dev board out of the box is not possible, as the interface chip used on the boards needs specialized drivers. To be able to program the Boards, those drivers must be installed first:
* Identify the USB interface chip used on your board. It is often located near the USB port and has the type written onto it, for example `SILABS CP2102`
* Check the manufacturer for drivers (for example: [SILABS CP2102](https://www.silabs.com/interface/usb-bridges/classic/device.cp2102?tab=softwareandtools))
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
* Select the appropriate COM port (depends on System/USB port)
* set BAUD rate to 460800
<div align = center>

![screenshot flash settings](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/FlashFirmware.png)

</div>

* Click `START` and wait for the upload to finish
<div align = center>

![screenshot flash finished](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/FlashFinished.png)

</div>

* After the firmware is installed, [modules can be added](Edit-Settings) depending on the connected hardware