# Description
Macros allow to script simple tasks like turning motors simultaneously or drive them to certain positions, handling everything on the hardware level. Combined with the command structure of the modules this already allows extensive customization without changes to the codebase (automatization tutorial coming soon).

## States
Every state is a collection of commands, instructions to other (or even this) module. A state is identified and referred to by a string. Once activated, all commands are executed in the specified order, one per main loop cycle of the program.

### State Settings
|setting| type |range|description|
|:-----:|:----:|:---:|:----------|
|   id  |String|  -- |name of the state; used to both call the state in commands and refer to it in status|
|infoLED|String|  -- |ID of an LED, module will instruct LED to display if changes are made to the module by a user|

## Commands
A command is one single, specific instruction to a module. The possible keys for the modules can be found on the pages of the individual modules.

### Command Settings
|  setting |  type |range|description|
|:--------:|:-----:|:---:|:----------|
| controlId| String|  -- | ID of the module to receive the command|
|controlKey| String|  -- | key tha identifies the command action  |
|controlVal|boolean<br />integer<br />float<br />String| -- | value assigned to the key<a href="#note1" id="note1ref"><sup>[1]</sup></a>|

**1.**<a id="note1" href="#note1ref">↑</a> may vary depending on the key. See the specific key of the addressed module to find the permitted types.
# Settings
* `controlKey` -- String, key that will be used instead of `xxxx` in the command and status structures to represent states<a href="#note2" id="note2ref"><sup>[2]</sup></a>
* `initState` -- String, specifies the state that the module will be initialized with<a href="#note3" id="note3ref"><sup>[3]</sup></a>
* `states` -- State, collection of up to 8 states that can be activated

**2.**<a id="note2" href="#note2ref">↑</a> The controlKey can be freely chosen and might be anything like `state`, `position`, `cartridge` -- whatever describes it best.  
**3.**<a id="note3" href="#note3ref">↑</a> it is assumed that all necessary initialization is taken care of by the individual modules -- this is the resulting state of initialization. **_No commands will be sent on initialization._** If you want a different state after the initialization is finished, use a separate state and activate it via custom event hooks.
# Command Keys
|key|type|range|description|
|:-------:|:-----:|:---:|:----------|
|getStatus|boolean|  -- |send status if _true_|
|   xxxx  | String|  -- |activate the specified state|
|   wait  |integer| > 0 |wait for the specified time (in ms) before resuming to execute commands|
|   hold  |boolean|  -- |wait indefinetely if _true_, resume execution if _false_|
| listen  | String|  -- |set a controlId to listen for, interrupting a wait or hold when the specified module signals _ready_<a href="#note4" id="note4ref"><sup>[4]</sup></a>|
| complete|integer| ≥ 0 |wait for the _ready_<a href="#note4"><sup>[4]</sup></a> signal of the last controlId or for the specified timeout (in ms), whatever occurs first; 0 defaults to infinite timeout|

**4.**<a id="note4" href="#note4ref">↑</a> while the module is waiting, it will listen for both internal _ready_ events or status events containing the field `"busy":false`. If one of these occur, it will resume normal operation. As a result the controlId that is waited for does not need to be located on the same hardware, but needs to emmit a status containing the busy field in case it is not (i.e. output, servo motor, stepper motor, macro).

# Status
```json
"controlId":"experimentSelection",
"status":
{
    "busy":false,
    "state":"pinhole"
}
```

* `busy` -- boolean, indicates that the module is currently in the process of activating a state when true
* `xxxx` -- String, identifier of the current state

# Events
* `busy` -- occurs when a state is activating and the module is currently in the process of executing commands or waiting for a timed condition
* `ready` -- occurs when a state has been successfully executed and the module is waiting for further commands