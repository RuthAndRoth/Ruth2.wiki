1. Gather the resources needed

     * Collada (.dae) files from Ruth2/Mesh (currently from Ruth2/Contrib/Ada Radius)
     * [[Ruth2 v4 Parts List]]
     * HUD Assembly resources from TBD
     * Textures to be used for skins, eyes, eyelashes, HUD skin (or the equivalent UUIDs if already available)
     * Special low lag 4x4 blank texture used on some components (OSGrid UUID: 7aa8a1f6-b1d1-4395-a335-f4ac58c37381 Second Life UUID: TBD)

2. Upload each mesh with the following settings in the mesh uploader:
     * For Second Life you must use a viewer with Havok. For OpenSimulator Havok is not available due to licensing constraints.
     * Allow the LOD settings to be the defaults. Note that custom settings for the the LODs for each mesh may be available from experiments by Serie Sumei to reduce the in world avatar complexity.
     * On the Physics tab, select "Lowest" for Physics.
     * On the Upload options tab, tick "Include skin weight". Leave the other options such as "Include joint positions" and leave Z offset at zero. 
     * Hit "Calculate Weights and fee" and when that finishes "Upload".
     * Make sure the uploaded mesh name is appropriate. It usually is set to a name for the part from Blender.  But for example the two eyes when uploaded may be named for one eye. Just rename it appropriately. Also immediately use the object description to set its upload date using the format yyyy.mm.dd (e.g. 2020-08-03 for 3rd August 2020) to be non-ambiguous internationally.

3. Prepare a small prim cube to be used as the "root prim" for each mesh by making a cube of size 0.01m x 0.01m x0.01m. Texture it with the 4x4 blank texture. Set it to 100% transparency. Note: this may be easier after assembly of each part unless you have show transparency on. 

4. Rez each mesh piece in world. Rez a copy of the root prim and link the mesh piece (select first) to the root prim (select last). CHECK THIS.... Move the root prim so it will not be outside the mesh avatar when the piece is worn. Its position is not critical as the main mesh piece automatically is located correctly relative to the avatar. To ???? or 0,0,0 wrt to mesh? Name the linked item with the piece name and set its description to the preparation date using the datwe format yyyy.mm.dd. Note having a separate root prim allows for its name to be anything, or renamed by a user without interfering with the underlying mesh piece name which is used by scripting. 

5. Attach each prepared mesh piece to an avatar by explicitly selecting a suitable attachment point. This point need not be unique but its best to spread the pieces round suitable attachment points rather than attach them all to some single default point ("left hand" will be used if you don't specify an attachment point).

6. Texture the faces of each mesh piece appropriately - usually by selecting the appropriate bakes texture (head, upper, lower, eyes), or applying a suitable textures - such as to the eyelashes). Note that if you find it difficult to select a worn mesh item or any face of it, you can edit the mesh piece by looking at the "Worn" items tab in Inventory and selecting "Edit" on the item, and then using the "Select Face" option with hte small arrows underneath that to move between the faces. Make sure to avoid the "Root Prim" which should be left with the 4x4 blank texture and set 100% transparent.

7. Detach each worn mesh piece from the avatar to ensure the settings are all saved.




