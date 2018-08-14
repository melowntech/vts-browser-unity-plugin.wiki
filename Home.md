# VTS Browser Integration Plugin For Unity 3D

## VTS Documentation

Documentation for the whole VTS can be found at [read the docs](https://melown.readthedocs.io/).
Documentation for the native browser libraries is at [its wiki](https://github.com/Melown/vts-browser-cpp/wiki).

## This Repository Contents

### Example Scenes

- [Navigation](scene-vts-navigation) - example with Camera Cmd Bufs and Map Navigation scripts
- [Free Flight](scene-free-flight) - example with Camera Objects and Map Make Local scripts
- [Collisions](scene-collisions) - example with Collider Probe script

### Scripts

- [Map](script-map) - fundamental class that represents the actual world
- [Map Make Local](script-map-make-local) - move the map such that specified lat-lon coordinates are at unity world origin
- [Map Navigation](script-map-navigation) - mouse controlled navigation of the map
- [Camera Cmd Bufs](script-camera-cmd-bufs) - camera for precise rendering but without actual game objects
- [Camera Objects](script-camera-objects) - camera that synchronizes game objects with the map
- [Collider Probe](script-collider-probe) - allows objects to physically interact with the map

### Prefabs

- [Render Prefab](prefab-render) - prefab of an object instantiated by Camera Objects script
- [Collider Prefab](prefab-collider) - an object instantiated by Collider Probe script

### Other Topics

- [Rendering](concepts-rendering) - cameras, materials and shaders in detail
- [Precision](concepts-precision) - an explanation of the issues caused by single floating point precision and how to solve them
- [Atmosphere](concepts-atmosphere) - physically inspired atmosphere rendering with VTS

## Other Related Repositories

- [VTS Browser CPP](https://github.com/Melown/vts-browser-cpp) - the native VTS browser libraries
- [Build Wrapper](https://github.com/Melown/vts-browser-cpp-build-wrapper) - a wrapper that embeds build scripts for all 3rd-party dependencies


