Internal Events are used to propagate state changes of a module to other modules on the same hardware. Every event includes the following 2 pieces of information:
1. `eventId` -- integer, identifies category of the condition that occured
2. `sourceId` -- String, ID of the module issueing the event
Internal events do not get forwarded to the socket server and are therefore only available to modules that share the same ESP32. However, Custom event Hooks can be created to execute commands when events occur.

# Event IDs
<div align="center">

| ID  |      event type     | source module |
|:---:|         :---:       |     :---:     |
|  0  |`socket disconnected`|               |
|  1  |  `socket connected` |[socket](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/socket.io-module#Events)|
|  2  |   `socket authed`   |               |
|     |                     |               |
|  3  | `wifi disconnected` |               |
|  4  |   `wifi connected`  |[WiFi](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/WiFi-module#Events)|
|     |                     |               |
|  5  |        `busy`       |               |
|  6  |       `ready`       |all<a id="note1ref" href="#note1"><sup>[1]</sup></a>|
|     |                     |               |
|  7  |    `time synced`    |[socket](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/socket.io-module#Events)|
|     |                     |               |
|  8  |      `debug on`     |               |
|  9  |     `debug off`     |core<a id="note2ref" href="#note2"><sup>[2]</sup></a>|
|     |                     |               |
|  10 | `input trigger low` |               |
|  11 | `input trigger high`|[input](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/input-module#Events)|

</div>

**1.**<a id="note1" href="#note1ref">↑</a> modules can signal `busy` on timed actions or while moving to indicate they are not ready to receive the next command. Followed by `ready` once the modul is available again.  
**2.**<a id="note2" href="#note2ref">↑</a> used by the module manager to sync the debug state accross all modules