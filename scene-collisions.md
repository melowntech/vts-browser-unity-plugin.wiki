# Collisions Scene

This scene is an example on the usage of [Collider probe](script-collider-probe) script.

The scene contains a Capsule (a player character).
The Capsule has a Rigid Body attached and will react to to physics.

The Capsule has a script attached for movement controls that are similar to any FPS type game.
Use mouse to look around.
Use WSAD keys to move.
Spacebar is used to detach the mouse cursor.

Script Rigid Body Activate disables movement of the Capsule until the map is loaded.
This is to prevent the Capsule from falling down under the terrain before the terrain is loaded.

The [Collider probe](script-collider-probe) also attached to the Capsule ensures that the map will load additional meshes for physics collisions.
