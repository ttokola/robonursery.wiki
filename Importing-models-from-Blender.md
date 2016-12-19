**The following applies to Blender unless mentioned otherwise.**


General guidelines for model creation:
- Models should have a scale of 1x1x1. In object mode, press Ctrl+A and select "Scale" to set the current scale to 1x1x1. The scaling is important due to the fact that some vector-based properties in Unity are dependent on the object scale.
- Models should be correctly oriented in Blender with the rotation in the transform pane reading 0 for all axes.
- Blender and Unity use different coordinate systems, so your object may appear correctly oriented, but with 90 degree rotations in Unity. See [[this|http://answers.unity3d.com/questions/319802/rotation-when-importing-from-blender.html]] discussion for details, and for a semi-automated fix, the script found [[here|https://forum.unity3d.com/threads/blender-unity-rotation-fix.181870/]] can be used.

The above points are unimportant for static models e.g. the enviroment, floors, ground etc. where we don't care about the scaling and rotation of the objects.

***

Unity supports Blender model importing out of the box, but there are a few caveats:

1. The whole Blender file is imported as a single object, separating models from the imported object breaks prefab connection.
2. Cycles textures cannot be imported without baking and applying them as an image texture.

Recommended remedies for the above quirks are as follows:

1. For easier asset sharing and to maintain proportions between objects, create all new models into the main MODELS.blend file. When importing a model into Unity, copy the "Empty.blend", open it in Blender, press Ctrl+Alt+O or select "Link" from the File menu, and select your model from the main MODELS.blend file. Back in Unity, import your model from this new file instead of the main MODELS.blend file.
2. Unity does not support algorithmic Cycles textures. Instead, if you are using procedural textures, they need to be baked into the model as image textures. A quick intro into baking can be found here: http://blender.stackexchange.com/questions/15510/possible-to-bake-texture-to-new-uv-map