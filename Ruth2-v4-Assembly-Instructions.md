1. Gather the resources needed

     * Collada (.dae) files from Ruth2/Mesh (currently from <https://github.com/RuthAndRoth/Ruth2/> Contrib/Ada Radius)
     * [[Ruth2 v4 Parts List]]
     * HUD Assembly resources from _TBD_
     * Textures to be used for skins, eyes, eyelashes, HUD skin (or the equivalent UUIDs if already available)
     * Skin textures in <https://github.com/RuthAndRoth/Skins> from Eloh Eliot and Linda Kellie.
     * Eyelashes textures in <https://github.com/RuthAndRoth/Skins> Outworldz.
     * Special low lag 4x4white texture used on some components in <https://github.com/RuthAndRoth/Skins> Ada Radius/4x4 Skins for Avatar Body

2. Upload each mesh with the following settings in the mesh uploader:
     * For Second Life use Firestorm 6.3.9 (or later) for Second Life only which includes the Havok physics libraries to get reliable mesh upload. Firestorm 6.3.9 includes an updated mesh uploader by Beq Janus.
     * For OpenSimulator use Firestorm 6.3.9 (or later) for OpenSimulator. Firestorm 6.3.9 includes an updated mesh uploader by Beq Janus.
     * Make sure the object name of the uploaded mesh name is appropriate. It usually is set by default in the mesh uploader to the name for the part that is used in Blender. But, for example, the two eyes when uploaded may be named for one eye. Rename such an uploaded object appropriately.
     * Options: Scale 1.0, Do not include textures, include skin weight, do not include joint positions, leave Z offset at zero.
     * Lower complexity meshes without compromising visual appearance can be obtained by using custom LOD settings. But the highest and medium settings are always set at the default to get the full resolution mesh at those LODs.
     * LODs for parts: Body elements with Torso and Legs: Default Default 100 100 (enables two legs to show); Eyeballs: Default Default 50 10; Eyelashes: Default Default Default Default; All Nails: Default Default 20 20; All other parts: Default Default 50 50.
     * On the Physics tab, select "Lowest" for Physics. Experiments using a TriPlane or Cube .dae mesh model for Physics indicate this does not reduce avatar complexity.
     * Do NOT use generate Normals, Analyze or any of the other mesh uploader tools.
     * Hit "Calculate Weights and Fee" and when that finishes "Upload".

3. After upload immediately use the object description to set each mesh part's upload date using the format yyyy-mm-dd (e.g. 2020-08-03 for 3rd August 2020) to be non-ambiguous internationally.

4. Prepare a small prim cube to be used as the "root prim" for each mesh by making a cube of size 0.01m x 0.01m x0.01m. Texture it with the 4x4white texture. Set it to 100% transparency. Note: this may be easier after assembly of each part unless you have show transparency on. 

5. Rez each mesh piece in world. Rez a copy of the root prim and link the mesh piece (select first) to the root prim (select last). Move the root prim so it will not be outside the mesh avatar when the piece is worn. Its position is not critical as the main mesh piece automatically is located correctly relative to the avatar. Name the linked item with the piece name and set its description to the preparation date using the date format yyyy.mm.dd. Note having a separate root prim allows for its name to be anything, or renamed by a user without interfering with the underlying mesh piece name which is used by scripting. 

6. Set each mesh piece to "Phantom". This is not relevant when the mesh is worn on the avatar, but could be useful if the mesh is rezzed in world.

7. Attach each prepared mesh piece to an avatar by explicitly selecting a suitable attachment point. This point need not be unique but its best to spread the pieces round suitable attachment points rather than attach them all to some single default point ("left hand" will be used if you don't specify an attachment point).

8. Texture the faces of each mesh piece appropriately - usually by selecting the appropriate Bakes on Mesh (bakes) texture (head, upper, lower, eyes), or applying a suitable texture for the part (such as to the eyelashes). Note that if you find it difficult to select a worn mesh item or any face of it, you can edit the mesh piece by looking at the "Worn" items tab in Inventory and selecting "Edit" on the item, and then using the "Select Face" option with the small arrows underneath that to move between the faces. Make sure to avoid the "Root Prim" which should be left with the 4x4white texture and set 100% transparent.  Set the "Alpha Mode" to "Alpha Masking" with cutoff 128. "Alpha Blending" mode also will work but may conflict with the common use of Alpha Blending in hair and clothing. If you see transparent parts around hair, clothing or eyelashes, check the alpha mode is consistent across all body parts.

9. It is recommended that the Eyelashes be treated differently and more like a hair attachment. Set the alpha mode to "Alpha Blending" for the Eyelashes and they may render more smoothly.

10. Detach each worn mesh piece from the avatar to ensure the settings are all saved.

11. To create a complete avatar select those mesh parts wanted. Others can be considered as extras or options.

## Toenails and Fingernails

The fingernails and toenails are structured with three faces to provide a range of customisation opportunities. The main top surface, a top surface nail edge and an underside. 

One suggestion from Ai Austin for setup is as follows:

     * nail top surface main part: 4x4 white; color: 236, 224, 220 (pink tint); transparency 80%; glow 0.01 | bumpiness None | shininess Use texture 4x4 white; Glossiness 200; Environment 20; Color 255,255,255.
     * nail top surface front edge: 4x4 white; color: 232,227,222 (cream tint); transparency 20%; glow 0.01 | bumpiness None | shininess Use texture 4x4 white; Glossiness 200; Environment 20, Color 255,255,255.
     * nail underside: 4x4 white; color: (skin tone e.g. 161,102,94); transparency 0%; glow 0.00 | bumpiness None | shininess Use texture 4x4 white; Glossiness 200; Environment 20; Color 255,255,255.

Skin Color Palette RGB Suggestions by, e.g., <https://colorswall.com/palette/2513/> has 6 HEX, RGB, LSL codes colors:

     * HEX: #c58c85    RGB: (197, 140, 133)   LSL: (0.773, 0.549, 0.549)
     * HEX: #ecbcb4    RGB: (236, 188, 180)   LSL: (0.925, 0.737, 0.706)
     * HEX: #d1a3a4    RGB: (209, 163, 164)   LSL: (0.820, 0.639, 0.643)
     * HEX: #a1665e    RGB: (161, 102, 94)    LSL: (0.631, 0.400, 0.369)
     * HEX: #503335    RGB: (80, 51, 53)      LSL: (0.314, 0.200, 0.208)
     * HEX: #592f2a    RGB: (89, 47, 42)      LSL: (0.349, 0.184, 0.165)

     * Nail Tints:
       HEX: #e8e3de    RGB: (232, 227, 222)   LSL: (0.910, 0.890, 0.871) Cream
       HEX: #ece0dc    RGB: (236, 224, 220)   LSL: (0.925, 0.878, 0.863) Pink

![colorswall.com/palette/2513 - Human Skin Tone Color Palette](https://github.com/RuthAndRoth/Ruth2/blob/master/Wiki/Human-Skin-Tone-Color-Palette-Colorswall-2513.png)
4x4 textures for these skin tones can be found at <https://github.com/RuthAndRoth/Skins/tree/master/RuthAndRoth/4x4%20Skin%20Tones>

Glossiness can be reduced for less shine. For a painted nail, change the nail top textures to no transparency, whatever colour or texture you want, and Shininess settings as above.

For the fashionistas you may wish to try using Bakes on Mesh (BoM) skin textures for the underside of each nail, and apply textures to the nails via the "Universal Wearable" using AUX bakes channels. The undersides of the fingernails and toenails, the area normally matched to skin tone, are set to the lower left corner of the texture, so you can use, for example, an upper body skin texture to match skin tones if that part is a reasonable close skin tone match and does not contain creator logos or other decoration. See this advice from Ada Radius at [[Toenails and Fingernails]].

## HUD

See [[HUD Assembly and Scripting]]

## UUIDs of Shared Skin and Other Textures

UUIDs of already uploaded skin textures for OSGrid and Second Life and included in the Resources box and in the OpenSim Inventory Archive (IAR) are given below. Sharing use of these and taking a copies to other grids rather than uploading fresh copies can improve efficiency for everyone. 

### OSGrid

     * 4x4alpha d350575d-4ff6-4c57-b8be-a754e1f3b3bd
     * 4x4white 7aa8a1f6-b1d1-4395-a335-f4ac58c37381
     * Eyelashes01 41ed17a7-5d55-4368-98f4-4f192c11b30f
     * Eyelashes02 931f0388-84d7-43be-8dd8-4b847c13ce62
     * Eyelashes03 cdaad651-06a3-4e36-b02b-420d9470bfe7
     * LK Female 1 Head e0462212-bd66-49e0-ba37-ac495c365ad4
     * LK Female 1 Upper d6bcf01c-1f78-4060-9415-38966627835f
     * LK Female 1 Upper Business 70c8313f-bab7-4515-8df1-970fe5fefe38
     * LK Female 1 Lower Normal a047f34a-35d8-4cb9-a0d8-8a4719b52140
     * LK Female 1 Lower Business 96da7a88-3678-46a5-a6f0-ebbb6a61a108
     * LK Female 1 Lower Extra Bushy 8b360686-e236-4d06-871a-ed0136f9714e
     * LK Female 1 Lower Landing Strip 5a2121f4-aece-4b7f-9bd0-c5ea9ba8a058
     * LK Female 1 Lower Shaved 6dcd2b78-050d-4fb6-a639-89366dcabadf
     * LK Professional Lady 1b Head 740f3b0a-78ee-4544-aba4-eff8404f3e28
     * LK Professional Lady 1b Upper 21f19eaa-ca57-4e2d-9fc2-f09c8e2a89e0
     * LK Professional Lady 1b Lower eff483cd-153f-4b60-aff9-0e4b2ffeea72
     * Ruth2 v3 HUD 1 U4U Head  a638c4f4-b5f4-49b3-919b-38abfc6b97f2
     * Ruth2 v3 HUD 1 U4U Upper 0d9956c0-98f5-4914-984b-382644ee502d
     * Ruth2 v3 HUD 1 U4U Lower 24cdde95-4afd-4bfa-b172-a09b2ec71281
     * Ruth2 v3 HUD 4 EE Head  28563855-f964-4667-ab95-7498fa2e60d7
     * Ruth2 v3 HUD 4 EE Upper 741b7ddc-3e2e-466e-838f-3fa1a9556167
     * Ruth2 v3 HUD 4 EE Lower 90464663-4767-4e8a-88fc-dd4a758a7aa8
     * Ruth2 v3 HUD 5 U4U Head  cfd192c3-6cb2-4488-9a09-2c97a1e089b2
     * Ruth2 v3 HUD 5 U4U Upper 6aade859-4f2d-4d1f-b98d-929e8f5c0fe0
     * Ruth2 v3 HUD 5 U4U Lower 74600efc-af08-42de-a121-d712a51b1386
     * Hair Base Light Blonde 95c60f47-b078-44c4-a2a3-27bad68dee19
     * Hair Base Light Brown 8e0d6fd2-4467-4d24-b7af-a7c3bd9505ec

### Second Life

     * 4x4alpha 7ff84540-3ac4-7366-352a-cf19e3219f88
     * 4x4white fe95e9e7-88bc-6789-af93-cd52a3f99040
     * Eyelashes01 a63598d2-3da7-98e7-fcde-c1d0f8d74b82
     * Eyelashes02 43433f05-6431-4392-739d-c02886c6f000
     * Eyelashes03 a6140a1e-a622-55ec-3017-a599fa37f3b6
     * LK Female 1 Head 42e763c0-ae0a-1204-24a8-73595f96b59b
     * LK Female 1 Upper dde28e90-811d-b2c7-5ce9-7cbccb269892
     * LK Female 1 Upper Business 34d6bb02-53bd-a329-f319-13afd28b81b1
     * LK Female 1 Lower Normal 7e34a173-1045-98b0-2eb9-305b118b3b6a
     * LK Female 1 Lower Business 63b32f03-ef12-4547-c0e5-717e75f4c950
     * LK Female 1 Lower Extra Bushy e8ee0f0b-e8f5-5b8b-1287-89a0371f9290
     * LK Female 1 Lower Landing Strip a02169a3-739c-1176-7c37-25602e160620
     * LK Female 1 Lower Shaved 689d8a22-d9b3-1aba-c258-9409337ac3fb
     * LK Professional Lady 1b Head e84e0582-0162-1437-18c9-11d13697438a
     * LK Professional Lady 1b Upper 04374899-7396-684b-ccfe-51f55b5432f2
     * LK Professional Lady 1b Lower 6f08e779-f299-bcf2-95a8-631661a9c145
     * Ruth2 v3 HUD 1 U4U Head  7d0a9a3a-5c84-44e9-eabd-525ac4c58364
     * Ruth2 v3 HUD 1 U4U Upper b79cecaa-ea44-2773-9a57-90633c08f6d1
     * Ruth2 v3 HUD 1 U4U Lower c1c28dc4-4fc9-f8fa-4d8a-60cdfcb81405
     * Ruth2 v3 HUD 4 EE Head  b4134824-9cd1-335c-912a-5222e11a115a
     * Ruth2 v3 HUD 4 EE Upper 600049fd-9781-4914-641b-eb2ba51d3151
     * Ruth2 v3 HUD 4 EE Lower b8dd42a1-d5c6-0ea7-5965-5a64e0426f84
     * Ruth2 v3 HUD 5 U4U Head  07d2c741-0829-27d0-982b-ac103349137a
     * Ruth2 v3 HUD 5 U4U Upper ea946000-0155-da2b-1a58-38b53c0f2aa5
     * Ruth2 v3 HUD 5 U4U Lower ea946000-0155-da2b-1a58-38b53c0f2aa5
     * Hair Base Light Blonde 9d47b801-c2e6-8c88-4656-ac49ff906513
     * Hair Base Light Brown ab5b376b-1e0b-df3c-ec13-d9f83a77b81c
