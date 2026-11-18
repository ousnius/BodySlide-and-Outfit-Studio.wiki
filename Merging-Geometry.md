Functionality for merging geometry (shapes) can be found under the **Shape > Merge Geometry...** menu in Outfit Studio. It copies the vertices and triangles of a source shape into a target shape.

The following dialog will open where you will need to choose two shapes for merging:

![Merge Geometry](http://i.imgur.com/Ial2p4g.png)

Essentially, you can only merge shapes that are set up in a similar way and use the same shader to prevent any unwanted results. The dialog lists any problems it finds for the chosen shapes. Errors prevent merging, warnings tell you what the merge will change to make the shapes fit together.

**Errors that prevent merging:**
* Target must be different from source.
* Resulting shape would have too many vertices.
* Resulting shape would have too many triangles.
* Shaders do not match. Make sure both shapes either have or don't have a shader and their shader type matches.
* Alpha property mismatch. Make sure both shapes either have or don't have an alpha property and their flags + threshold match.

**Warnings:**
* Partitions do not match. The merge matches partitions by their slots and creates the partitions the target is missing.
* Segments do not match. The merge matches segments and sub segments by their IDs and creates the ones the target is missing.
* Base texture doesn't match. The merged shape uses the texture paths of the target shape.
* Transforms do not match. The merge applies the transforms of both shapes to their geometry and clears them, without moving the meshes.

It is still up to you to check that the other shape and shader properties are compatible, or merging will likely have side effects.

**Delete source shape:**  
By default the source shape will be deleted after the merge, but there is an option to keep it. By keeping the source shape, you will receive a shape with both of their geometry merged but also still have the original left to work with.
