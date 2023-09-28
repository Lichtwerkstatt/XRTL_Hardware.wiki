* buy esp32cam dev board with ov2640 camera
* get power supply
* [FTDI programmer](https://randomnerdtutorials.com/program-upload-code-esp32-cam/)
* [external antenna](https://randomnerdtutorials.com/esp32-cam-connect-external-antenna/)
* [free focus](https://electronics.stackexchange.com/a/581030)
# Description
Only available with ESP32-cam board with OV2640 camera. Manages the camera settings and initialization, sends images to the server via socket.io.

# Requirements
* ESP32-cam with OV2640 camera
* external antenna
* usb connector
# Preparations
* install external antenna
* install usb connector
* power up
# Notes
* only 2 fully functional GPIO are free and exposed: $14$ and $15$
* on some hardware revisions, one of the $GND$ pins is not functional
<div align="center">
<img width="500" src="https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/images/ESPCam description.jpg">
</div>