Internal Events are used to propagate state changes of a module to other modules on the same hardware. Every event includes the following 2 pieces of information:
1. `eventId` -- integer, identifies category of the condition that occurred
2. `sourceId` -- String, ID of the module issuing the event.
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

1. <a id="note1" href="#note1ref">↑</a>modules can signal `busy` on timed actions or while moving to indicate they are not ready to receive the next command. Must be followed by `ready` once the module is available again.  
2. <a id="note2" href="#note2ref">↑</a>used by the module manager to sync the debug state across all modules

# Custom Event Hooks
In order to automate tasks on certain conditions, every `ESP32` can hold up to 16 custom event hooks that each hold a single [command](https://github.com/Lichtwerkstatt/XRTL_Hardware/wiki/Socket-Events#Command). In order for a command to be activated, 2 conditions that constitute the event hook must be met:
1. `listeningId`: the event hook only reacts if the module issuing the event matches this exactly (wildcard `*` allows for any `sourceId` to satisfy this check)
2. `eventId`: the event type of the occurring event

# Managing Event Hooks
In order to edit, add or delete event hooks, connect the ESP32 via serial interface and start the setup routine by sending the text `setup` over the interface. The firmware will then list the currently initialized modules and some management options. Choose the option to manage internal events by sending `i` over the interface. The listed event hooks can then be edited or removed or entirely new ones created. The following information is needed for every event hook:

|Name        |Type                                       |Description                                                                          |
|:----------:|:-----------------------------------------:|:------------------------------------------------------------------------------------|
|eventId     |integer                                    |specifies what [type](#event-ids) of event to listen for                               |
|listeningId |String                                     |`controlId` of the module issuing an event to listen for                             |
|controlId   |String                                     |`controlId` of the module to receive the associated command                          |
|controlKey  |String                                     |command key of the receiving module<a id="note3ref" href="#note3"><sup>[3]</sup></a> |
|valueType   |integer                                    |defines what type the value can take<a id="note3ref" href="#note3"><sup>[3]</sup></a>|
|controlValue|boolean<br />integer<br />float<br />String|value accompanying the `controlKey`<a href="#note4"><sup>[4]</sup></a>                   |

3. <a id="note3" href="#note3ref">↑</a>both the available `controlKey`s and the corresponding type of `controlValue` depend on the type of module addressed, see the individual modules for further information
4. <a id="note4" href="#note4ref">↑</a>only 4 types of controlValue are available (check module in question for permitted type), identified by number:

<div align="center">

| # |Type   |
|:-:|:-----:|
| 0 |bool   |
| 1 |integer|
| 2 |float  |
| 3 |String |

</div>