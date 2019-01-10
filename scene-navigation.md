# VTS Navigation Scene

This scene is an example on the usage of [Camera Cmd Bufs](script-camera-cmd-bufs) and [Navigation](script-navigation) scripts.

The camera has Navigation attached, which captures mouse events and changes the internal VTS camera.
The [Camera Cmd Bufs](script-camera-cmd-bufs) is then configured to use the properties (and transformation) of the internal VTS camera.

You may notice that this camera has no [precision](concepts-precision) loss, no matter if you look at the whole planet from space, or at a street from a pedestrian perspective.
However, the rendering is done through Unity Command Buffers and there are no actual game objects.
