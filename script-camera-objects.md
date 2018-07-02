# Camera Objects

Attach this script to a game object with regular Unity Camera.

This script will query the map every frame and instantiate [Render Prefab](prefab-render) for each visible mesh.
The instantiated objects will then be rendered with the Unity camera as any other objects would.

Note that, even that these objects are actually accessible in the game and in the editor, they do not have (and should not have) a collider.
Therefore, the objects should be easily passable through by any other objects.
To allow collisions, use [Collider Probe](script-collider-probe) script.

Since this script instantiates actual Unity Game Objects, their transformation is stored in the unity Transform component, which uses single precision floating point numbers.
Therefore, the objects do not have sufficient [precision](concepts-precision) to work on the whole scale from planets to city streets.
To solve the issue see the [precision](concepts-precision) topic.

See [rendering](concepts-rendering) for more details about cameras, materials and shaders.
