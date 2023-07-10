Internal Events are used to propagate state changes of a module to other modules on the same hardware. Every event includes the following 2 pieces of information:
1. `eventId` -- integer, identifies category of the condition that occured
2. `sourceId` -- String, ID of the module issueing the event.
Internal events do not get forwarded to the socket server and are therefore only available to modules that share the same ESP32. However, Custom event Hooks can be created to execute commands when events occur.

Due to the `eventId` being somewhat limited in the information it can carry, internal events are used for syncing major information with other modules on the same hardware. For more structured/verbose information [socket events](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/Socket-Events) should be used.

# Event IDs
<div align="center">

| ID  |      event type     | source module |
|:---:|         :---:       |     :---:     |
|  0  |`socket disconnected`|     socket    |
|  1  |  `socket connected` |     socket    |
|  2  |   `socket authed`   |     socket    |
|     |                     |               |
|  3  | `wifi disconnected` |      WiFi     |
|  4  |   `wifi connected`  |      WiFi     |
|     |                     |               |
|  5  |        `busy`       |all<a id="note1ref" href="#note1"><sup>[1]</sup></a>|
|  6  |       `ready`       |all<a href="#note1"><sup>[1]</sup></a>|
|     |                     |               |
|  7  |    `time synced`    |     socket    |
|     |                     |               |
|  8  |      `debug on`     |core<a id="note2ref" href="#note2"><sup>[2]</sup></a>|
|  9  |     `debug off`     |core<a href="#note2"><sup>[2]</sup></a>|
|     |                     |               |
|  10 | `input trigger low` |     input     |
|  11 | `input trigger high`|     input     |

</div>

1. <a id="note1" href="#note1ref">↑</a>modules can signal `busy` on timed actions or while moving to indicate they are not ready to receive the next command. Followed by `ready` once the modul is available again.  
2. <a id="note2" href="#note2ref">↑</a>used by the module manager to sync the debug state accross all modules

# Custom Event Hooks
In order to automate tasks on certain conditions, every `ESP32` can hold up to 16 custom event hooks that each hold a single [command](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/Socket-Events#Command). In order for a command to be activated, 2 conditions that constitute the event hook must be met:
1. `listeningId`: the event hook only reacts if the module issuing the event matches this exactly (wildcard `*` allows for any `sourceId` to satisfy this check)
2. `eventId`: the event type of the occuring event

For example an output could be turned off if a connection is lost or if a temperature sensor registers values outside a certain parameter range with this methode.