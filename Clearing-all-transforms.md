There are different types of transforms, such as:
* Node transforms (e.g. NiNode)
* Static shape transforms (e.g. NiTriShape, BSTriShape, ...)
* Global-to-skin transforms (NiSkinData, not saved to file for FO4)
* Bone transforms (NiSkinData, BSSkin::BoneData) for each bone

Sometimes, when meshes are aligned in Outfit Studio **but transforms aren't dealt with** (cleared by the user or redone), they can **appear in a wrong spot in-game or become invisible** as you get closer, as the game might think they are "out-of-bounds" (not visible by the player, even though they're clearly on screen).

### One way to clear them is to:
1. Make sure the shapes appear correctly aligned with a clean reference mesh (such as the body) in Outfit Studio. If they do not, use the transform tool (F) or **Shape > Move...** to align them.
2. Use the **Edit > Reset Transforms** command once. For every skinned shape, it applies the global-to-skin transform to the vertices and clears it, and clears the shape transform, so the shapes don't move. The root node transform is cleared too when all shapes are skinned. Shapes without skinning are left as they are.
3. For shapes without skinning, or to clear a single shape, go into the [[Shape Properties]] ("Coordinates" tab) of the shape and set the origin/rotation to 0,0,0 and the scale to 1.0. Make sure "_Recalculate geometry's coordinates so it doesn't move_" is checked and click OK. Repeat this for each shape.