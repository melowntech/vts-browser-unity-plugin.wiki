# VTS Browser Integration Plugin For Unity 3D

## VTS Documentation

Documentation for the whole VTS can be found at [read the docs](https://melown.readthedocs.io/).
Documentation for the native browser libraries is at [its wiki](https://github.com/Melown/vts-browser-cpp/wiki).

## This Repository Contents

### Scripts

- [Map](script-map) - fundamental class that represents the actual world
- [Map Make Local](script-map-make-local) - move the map such that specified lat-lon coordinates are at unity world origin
- [Map Navigation](script-map-navigation) - mouse controlled navigation of the map
- [Camera Cmd Bufs](script-camera-cmd-bufs) - camera for precise rendering but without actual game objects
- [Camera Objects](script-camera-objects) - camera that synchronizes game objects with the map
- [Collider Probe](script-collider-probe) - allows objects to physically interact with the map

### Prefabs

- [Render Prefab](prefab-render) - prefab of an object instantiated by CameraObjects script
- [Collider Prefab](prefab-collider) - an object instantiated by ColliderProbe script

### Scenes

- [Vts Navigation](scene-vts-navigation) - example with CameraCmdBufs and MapNavigation scripts
- [Free Flight](scene-free-flight) - example with CameraObjects and MapMakeLocal scripts

### Other Topics

- [Rendering](concepts-rendering) - shaders and materials explanation
- [Precision](concepts-precision) - an explanation of the issues caused by single floating point precision and how to solve them
- [Atmosphere](concepts-atmosphere) - physically inspired atmosphere rendering with VTS

## Other Related Repositories

- [VTS Browser CPP](https://github.com/Melown/vts-browser-cpp) - the native VTS browser libraries
- [Build Wrapper](https://github.com/Melown/vts-browser-cpp-build-wrapper) - a wrapper that embeds build scripts for all 3rd-party dependencies


