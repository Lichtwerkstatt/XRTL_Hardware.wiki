# Description
Aims to establish and maintain a connection to a specified socket.io server, tries to recover if a connection attempt is unsuccessful. Handles further steps needed for the socket.io connection, including time synchronization and creation of JWT tokens.
# Settings
* `ip` -- IP the module will try to connect to (example: "192.168.0.1")
* `port` -- port of the socket.io server
* `url` -- url containing further parameters for the socket connection (example: "/socket.io/?EIO=4")
* `key` -- shared secret used for creation of a JWT token to connect to server
* `component` -- unique componentId identifying the hardware
* `useSSL` -- set to true if server uses SSL connection

# Status
This module provides no status information.

# Events
* `socket disconnected` -- occurs when the socket was disconnected or a connection could not be established within the timeout window (5 s)
* `socket connected` -- occurs when a connection to the socket server was established succesfully
* `time synced` -- occurs when the current system time passes a sanity check and therefore likely synced to an NTP server<a href="#note1" id="note1ref"><sup>[1]</sup></a>
* `socket authed` -- occurs when the client was successfully authenticated by the server as acknowledged by an `Auth` event

<a id="note1" href="#note1ref"><b>[1]</b></a> the socket client will only be started once this event occured because the time is needed for the authentication