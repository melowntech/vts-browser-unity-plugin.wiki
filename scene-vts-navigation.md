# VTS Navigation Scene

This scene is an example on the usage of [Camera Cmd Bufs](script-camera-cmd-bufs) and [Map Navigation](script-map-navigation) scripts.

The map has MapNavigation attached, which captures mouse events and changes an internal camera of the map.
The actual unity camera is then configured to acquire the properties (and transformation) of the map's internal camera.

Holding and dragging LMB is panning the map.
RMB controls the camera orientation.
Finally, mouse wheel controls the zoom.

You may notice that this camera has no [precision](concepts-precision) loss, no matter if you look at the whole planet from space, or at a street of a city from a pedestrian perspective.
However, the rendering is done through Unity Command Buffers and there are no actual game objects.
