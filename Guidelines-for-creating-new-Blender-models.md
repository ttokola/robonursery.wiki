**The following applies to Blender unless mentioned otherwise.**


General guidelines for model creation:
- Models should have a scale of 1x1x1. In object mode, press Ctrl+A and select "Scale" to set the current scale to 1x1x1. The scaling is important due to the fact that some vector-based properties in Unity are dependent on the object scale.
- Models should be correctly oriented in Blender with the rotation in object mode being 90 around the X axis (read below why this is the case) and 0 around the Y a Z axes.

***

Unity supports Blender model importing out of the box, but there are a few caveats:

1. Model appears rotated in the inspector.
2. The whole Blender file is imported as a single object, separating models from the imported object breaks prefab connection.
3. Cycles textures cannot be imported without baking and applying them as an image texture.

Recommended remedies for the above quirks are as follows:

1. In object mode, rotate the model -90 degrees around the X-axis, then use Ctrl+A and select "Rotation" to apply the rotation to the object. Then, still in object mode, rotate the model 90 degrees around the X-axis. The object should now be correctly oriented, with the transform panel reading 90 degrees for the X-axis rotation.
2. Create new models into the main MODELS.blend file, for easier asset sharing and to keep objects in proportion. When you want to import the model into Unity, copy the "Empty.blend", open it in Blender, press Ctrl+Alt+O or select "Link" from the File menu, and select your model from the main MODELS.blend file. Back in unity, use this new file with the single model when adding it into Unity.
3. Algorithmic Cycles textures do not get automatically imported into Blender. The textures need to be baked into the model as image textures. A quick intro into baking can be found here: http://blender.stackexchange.com/questions/15510/possible-to-bake-texture-to-new-uv-map