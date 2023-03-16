* Get the [Flash Download Tool](https://www.espressif.com/en/support/download/other-tools) from espressif
* Download the binary file from the [repository](https://github.com/Lichtwerkstatt/XRTL_Hardware/tree/main/firmware/merged_binaries) for your device (most likely: `esp32dev.bin`)
* Unzip and start the flash tool
* Select `ESP32` as ChipType and press `OK`
* Press `...`, navigate to and select the downloaded binary
* Select the binary for upload and use `0x0` as target offset
* Check `DoNotChgBin`
* Select correct COM port and set BAUD rate to 460800
* Click `START` and wait for the upload to finish