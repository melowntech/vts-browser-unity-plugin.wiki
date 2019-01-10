# Map Navigation

Attach this script to an object with any VTS camera.

This script will capture mouse motion and button states, transform it into pan, rotate and zoom events and call relevant API of the browser library.
This script is only changing the internal state of the VTS camera.
To actually use it, configure the camera to use VTS transformation.
See [rendering](concepts-rendering) for more details.
