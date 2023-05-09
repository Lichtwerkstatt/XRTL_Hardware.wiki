# Description
Only available with ESP32-cam board with OV2640 camera. Manages the camera settings and initialization, sends images to the server via socket.io.

# Settings
No permanent settings, camera settings can be adjusted during operation.

# Command Keys
* `gray` -- boolean, if true the image will become RGB grayscale
* `brigthness` -- integer in (-2,2). Adjust brightness slightly
* `exposure` -- integer in (0,1200). Adjust brightness setting
* `contrast` -- integer in (-2,2). Adjust contrast slightly
* `stream` -- boolean, camera starts sending pictures if set to true
* `virtualPan` -- integer, increase virtual pan stage if > 0 and decrease if < 0
* `virtualTilt` -- integer, increase virtual tilt stage if > 0 and decrease if < 0
* `virtualZoom` -- integer, increase virtual zoom stage if > 0 and decrease if < 0
* `frameSize`<a id="frameSize"></a> -- integer, adjust the frame size to one of the following options:
<div align="center">

| option  |   name  |frame size |
| :---:   |   :---: |  :---:    |
|   5     |   QVGA  |320 x 140  |
|   6     |   CIF   |400 x 296  |
|   8     |   VGA   |640 x 480  |
|   9     |   SVGA  |800 x 600  |
|  10     |   XGA   |1024 x 768 |
|  12     |   SXGA  |1280 x 1024|
|  13     |   UXGA  |1600 x 1200|

</div>

# Status
* `stream` -- boolean, camera is continuously sending images to the server if true
* `frameSize` -- integer, represents frame size (see <a href="#frameSize">↑above</a>)
* `gray` -- boolean, images are sent as grayscale if true
* `exposure` -- integer, current setting for the exposure of the camera
* `contrast` -- integer, current setting for the contrast of the camera