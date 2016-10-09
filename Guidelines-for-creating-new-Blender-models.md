**The following applies to Blender unless mentioned otherwise.**


General guidelines for model creation:
- Models should have a scale of 1x1x1. In object mode, press Ctrl+A and select "Scale" to set the current scale to 1x1x1. The scaling is important due to the fact that some vector-based properties in Unity are dependent on the object scale.
- Models should be correctly oriented in Blender with the rotation in object mode being 90 around the X axis (read below why this is the case) and 0 around the Y a Z axes.

***

Unity supports Blender model importing out of the box, but there are a few caveats:

1. Model appears correctly oriented, but rotation is non-zero in the inspector.
2. The whole Blender file is imported as a single object, separating models from the imported object breaks prefab connection.
3. Cycles textures cannot be imported without baking and applying them as an image texture.

Recommended remedies for the above quirks are as follows:

1. In object mode, rotate the model -90 degrees around the X-axis, then use Ctrl+A and select "Rotation" to apply the rotation to the object. Then, still in object mode, rotate the model 90 degrees around the X-axis. The object should now be correctly oriented, with the transform panel reading 90 degrees for the X-axis rotation.
2. For easier asset sharing and to maintain proportions between objects, create all new models into the main MODELS.blend file. When importing a model into Unity, copy the "Empty.blend", open it in Blender, press Ctrl+Alt+O or select "Link" from the File menu, and select your model from the main MODELS.blend file. Back in Unity, import your model from this new file instead of the main MODELS.blend file.
3. Unity does not support algorithmic Cycles textures. Instead, the textures need to be baked into the model as image textures. A quick intro into baking can be found here: http://blender.stackexchange.com/questions/15510/possible-to-bake-texture-to-new-uv-map