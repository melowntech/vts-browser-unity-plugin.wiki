# Rendering

The [Map](script-map) represents a data source only, it does not render anything.
The actual rendering is done with [Camera Cmd Bufs](script-camera-cmd-bufs) or [Camera Objects](script-camera-objects) attached to Game Object with Unity Camera component.

## Camera

### Multiple Cameras

The VTS Browser as well as the Unity plugin allows for multiple cameras on single map.
This is as simple as attaching some VTS Camera component to multiple Unity cameras.

#### Stereoscopic Rendering

Use [Camera Objects](script-camera-objects).
If you notice issues with missing objects at screen edges, make a dummy Camera that is offset backwards from the original camera.
Then configure the dummy camera so that its frustum encompasses the original camera frustum with some added borders around.

### VTS vs. Unity Control

The Camera component has three properties, that can be set to Vts or Unity:
- Transformation - the camera position and rotation are updated to correspond to the internal navigation camera in VTS map, or the transformation of the Game Object is used.
- Near and Far - the distance to near and far clipping planes is computed by the VTS in such a way that it works well for the used position, or are set from the Camera component.
  Note that the clipping planes are computed independently of the Game Objects that should be rendered. The VTS will only consider the map (terrain).
- Fov - the field of view can be controlled by the VTS or by the Unity Camera component.

Whenever you use the VTS setting, it will override the value in the Unity Camera component too.
This is to make rendering of Unity Objects consistent with rendering of the map.

## Materials

The [Camera Cmd Bufs](script-camera-cmd-bufs) has a field for material that will be used for the rendering.

The [Camera Objects](script-camera-objects) will instantiate the configured [Render Prefab](prefab-render).
To change the material used for the rendering, make your own prefab with it.

### Shaders

The VTS has some additional requirements on the shader.
- two uv sets - internal and external
- two textures - color and mask (the two uv sets do not directly map to the textures)
- discarding fragments by uv (always uses external uv)
- discarding fragments with the mask texture (uses internal or external uv, based on uniform value)
- color with the texture (same uv as mask) and uniform

The shader provided with this plugin is for unlit surfaces only.
However, you may use it as an inspiration to write your own lit shader too.

See [Atmosphere](concepts-atmosphere) topic for information about rendering VTS atmosphere.


