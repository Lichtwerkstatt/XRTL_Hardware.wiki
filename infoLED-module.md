# Description
Based on a Neopixel LED or LED chain a basic feedback element is created, making simple information like connection status or motor states accessible to users by color and sequence of the LEDs.

# Settings
* `pin` -- integer, pin number that the LED is connected to
* `pixel` -- integer, number of pixels on the chain

# Command Keys
* `hold` -- boolean, keep the LEDs on after a timed pattern has expired, turning off hold after expiration will instantly turn off all LEDs
* `color` -- String, specify the color to be displayed<a href="#note1" id="note1ref"><sup>[1]</sup></a>
* `const` -- integer, all LEDs light up for the specified time (in ms)
* `pulse` -- integer, all LEDs will be pulsing in intensity for specified time (in ms)
* `cycle` -- integer, turn on the LEDs successively, all LEDs will be on after the specified time (in ms)

**1.**<a id="note1" href="#note1ref">↑</a> formated as HTML color string (e.g. `#FF00FF` represents magenta). Colors are converted to [HSV color space](https://en.wikipedia.org/wiki/HSL_and_HSV). Note that the value (brightness) is discarded and replaced with a default to obtain a uniform look and avoid overly bright LEDs

# Status
This module does not provide a status.

# Events
This module is passive and does not emit events.