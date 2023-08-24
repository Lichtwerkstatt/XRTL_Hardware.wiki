# Description
The WiFi module handles the connection of the ESP32 to the WiFi network, making sure a connection is established and trying to recover if no connection can be established.

# Settings
|  setting |  type |default    |range|description|
|:--------:|:-----:|:---------:|:---:|:----------|
|   ssid   | String|"ssid"     | – | SSID of the network the device will try to connect to|
| password | String|"password" | – | password to connect to the network
|enterprise|boolean|  _false_  | – | set to true if the network is an enterprise level WiFi, making additional options available|
| username | String|  "user"   | – | username used for the login of the network<a href="#note1" id="note1ref"><sup>[1]</sup></a>|
| anonymous| String|"anonymous"| – | anonymous identity used within the network<a href="#note1"><sup>[1]</sup></a>|

1. <a href="#note1ref" id="note1">↑</a>only available if `enterprise` is _true_

# Command Keys
This module is passive and does not accept commands, only reacts to internal events.

# Status
This module does not provide status information.

# Events
* `wifi disconnected` – occurs when the WiFi is disconnected from the network
* `wifi connected` – occurs when the connection to a network has been established