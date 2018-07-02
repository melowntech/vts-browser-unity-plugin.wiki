# Map Navigation

Attach this script to an object with [Map](script-map).

This script will capture mouse motion and button states, transform it into pan, rotate and zoom events and call relevant API of the browser library.
Therefore, this script is only changing the internal state of the map (inside the browser library).
To actually use it, configure the camera to use vts controls.
See [rendering](concepts-rendering) for more details.

The behavior of this navigation can be more finely tweaked by changing options (Run Config) on the map itself.
