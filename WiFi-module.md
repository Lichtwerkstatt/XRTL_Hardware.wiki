# Description
The WiFi module handles the connection of the ESP32 to the WiFi network, making sure a connection is established and trying to recover if no connection can be established.
# Settings
* `ssid` -- SSID of the network the device should try to connect to
* `password` -- password for the network
* `enterprise` -- enterprise level WiFi network means credentials are needed for successful login
* `username` -- username used for the login of an enterprise level WiFi
* `anonymous` -- anonymous identity used in the enterprise network

# Status
This module does not provide status information.

# Events
* `wifi disconnected` -- occurs when the WiFi is disconnected from the station
* `wifi connected` -- occurs when the connection to a station has been established
