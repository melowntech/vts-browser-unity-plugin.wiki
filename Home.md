# VTS Browser Integration Plugin For Unity 3D

## VTS Documentation

Documentation for the whole VTS can be found at [read the docs](https://vts-geospatial.org/).
Documentation for the native browser libraries is at [its wiki](https://github.com/melowntech/vts-browser-cpp/wiki).

## This Repository Contents

### Example Scenes

- [Navigation](scene-navigation) - example with Camera Cmd Bufs and Map Navigation scripts
- [Free Flight](scene-free-flight) - example with Camera Objects and Map Make Local scripts
- [Collisions](scene-collisions) - example with Collider Probe script
- [Coordinates](scene-coordinates) - shows unity world and VTS navigation coordinates of a point
- [Shifting Origin](scene-shifting-origin) - example application of the shifting origin
- [Searching](scene-searching) - shows how to use searching provided by VTS
- [Splitscreen](scene-splitscreen) - shows usage of multiple cameras each with individual navigation

### Scripts

- [Map](script-map) - fundamental class that represents the actual world
- [Map Make Local](script-map-make-local) - move the map such that specified lat-lon coordinates are at unity world origin
- [Navigation](script-navigation) - mouse controlled navigation of the map
- [Camera Cmd Bufs](script-camera-cmd-bufs) - camera for precise rendering but without actual game objects
- [Camera Objects](script-camera-objects) - camera that synchronizes game objects with the map
- [Collider Probe](script-collider-probe) - allows objects to physically interact with the map
- Map Shifting Origin
- Object Shifting Origin

### Concepts

- [Rendering](concepts-rendering) - cameras, materials and shaders in detail
- [Atmosphere](concepts-atmosphere) - physically inspired atmosphere rendering with VTS
- [Precision](concepts-precision) - an explanation of the issues caused by single floating point precision and how to solve them
- [Shifting Origin](concepts-shifting-origin) - dynamically moved local space with Map Make Local

## Other Related Repositories

- [VTS Browser CPP](https://github.com/melowntech/vts-browser-cpp) - the native VTS browser libraries
- [Build Wrapper](https://github.com/melowntech/vts-browser-cpp-build-wrapper) - a wrapper that embeds build scripts for all 3rd-party dependencies


