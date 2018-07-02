# Camera With Command Buffers

Attach this script to a game object with regular Unity Camera component.

This script will query the map every frame and use Unity Command Buffers for rendering the acquired meshes.
This approach imposes some limitations, such as a problem with rendering shadow maps.
However, this optimized rendering path has the advantage of absolutely no [precision](concepts-precision) loss.

See [rendering](concepts-rendering) for more details about cameras, materials and shaders.

