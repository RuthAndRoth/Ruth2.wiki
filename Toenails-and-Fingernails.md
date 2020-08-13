The fingernails and toenails can be set up for Bakes on Mesh (BoM), or textured without BoM as follows:

Universal clothing layer with the usual textures for Head, Upper and Lower tattoos, that will be used for HEAD, UPPER and LOWER in the BoM settings for the mesh body. The fingernail textures in Aux1 Tattoo, where you can use the Upper skin texture (for both fingernails and toenails - I have it mapped to the lower left corner of the upper body skin texture), or any skin tone. Aux2 and Aux3 tat layers can both have 4x4px white textures. 

I wasn't able to control the numbering of the faces on the nails, so for now BAKED_AUX_1 seems to be associated with Face 1, BAKED_AUX_2 to Face 0, and BAKED_AUX_3 to Face 1. If we decide to distribute with BoM at all, we might change that. 
 
The underlayer (skin matching) face of the fingernails or toenails, in the texture settings, can be set to
     Texture (diffuse) Alpha mode: Alpha masking with Cutoff 128.
     Bake: BAKED_AUX_1
     Shininess (specular) can use the same white 4x4px texture, Glossiness set to 200 (or less for less shine) and Environment 20, with whatever color you want for the highlight.  
     
The top layer, in the texture settings can be set to
     Texture the same white 4x4px texture
     Bake: BAKED_AUX2
     Transparency 80% and Glow .01 (to keep the alphas from clipping) for a natural nail - the skin color from the underlayer will show through. For a painted nail, no transparency, whatever color or texture you want, and Shininess settings as in the previous paragraph. 

The nail tip, in the texture settings can be set to
     Texture (diffuse) the same white 4x4px texture
     Bake: BAKED_AUX3
     Transparency can be 20% for a natural nail. For a painted nail you'll probably want no transparency and the above settings for Shininess. 
     Color: leave white for a French manicure, same color as the top layer for a painted nail. 

There's a box of 4x4 textures out on my shelves at the OSGrid RuthAndRoth region, and they can also be found in the Skins repository under Contrib > Ada Radius.

## For Fingernail and Toenail Designers

The UV map islands are arranged as follows:
The tops of the fingernails and toenails are all in the same position, stacked on top of each other in each UV map. The center of these faces is x=4.25, y=.475.
 
The undersides of the fingernails and toenails, the area normally matched to skin tone, are stacked in the lower left corner, so you can use an upper body skin texture to match skin tones, if the skin designer left that area as the background skin tone. 
The center of these faces are x=.09, y=.1

The undersides of the nail tips are stacked at x=.85, y=.1

## Fingernail and Toenail Vertices and Triangle Counts

* FeetFlatToenails     1624 verts, 3420 tris 
* FeetHighToenails    1590 verts, 3352 tris 
* FeetMedToenails    1624 verts, 3420 tris 
* FingernailsLong      2010 verts, 3900 tris 
* FingernailsMed       1630 verts, 3436 tris 
* FingernailsOval       2150 verts, 4380 tris 
* FingernailsPointed  1780 verts, 3460 tris 
* FingernailsShort      1412 verts, 2976 tris 

Ada Radius 2020-07-30
