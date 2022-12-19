# Description
Aims to establish and maintain a connection to a specified socket.io server, tries to recover if a connection attempt is unsuccessful. Handles further steps needed for the socket.io connection, including time synchronization and creation of JWT tokens.
# Settings
* `ip` -- IP the module will try to connect to (example: "192.168.0.1")
* `port` -- port of the socket.io server
* `url` -- url containing further parameters for the socket connection (example: "/socket.io/?EIO=4")
* `key` -- shared secret used for creation of a JWT token to connect to server
* `component` -- unique componentId identifying the hardware
* `alias` -- alternative componentId the ESP32 will also respond to (leave empty if not applicable)
* `useSSL` -- set to true if server uses SSL connection