This is a small list of the properties found within this shader and what they do.

### Main properties
* **Main Texture:** the Albedo of the material.
* **Normal Map:** the Normal Map of the material. Supports Scale property.
* **Emission Map:** the Emission Map and emission color of the material. Emission is enabled as soon as the emission color is set to something other than black. For more information on emission maps, [check out the Unity documentation.](https://docs.unity3d.com/Manual/StandardShaderMaterialParameterEmission.html)
* **Sidedness:** which side of the model should be displayed (Both, Front, Back). Set to "both" by default. Corresponds to Cull Off, Cull Back and Cull Front respectively in Shaderlab.
* **Render Mode:** the main render mode of the material. Determines whether the material is Opaque or Transparent. Opaque has a render queue of 2000 (Geometry), and no blending enabled.
* **Cutout:** whether alpha cutout/alpha testing is enabled. Alpha Cutoff slider determines the cutoff point. If the texture's alpha value is under the cutoff value, the pixel is clipped/discarded. This can be used in conjunction with transparency. If the render mode is set to opaque, this also changes the render queue to 2450 (AlphaTest).
* **ZWrite:** Whether the object should write to the depth buffer (corresponds to ZWrite On/Off in Shaderlab). This should almost always be enabled for opaque objects, and should ideally be disabled for transparent objects.
* **Tiling and Offset:** Changes the tiling and offset of UV0 (the first UV map). Affects every UV-mapped texture. Allows you to tile or offset the texture.

### Toon Lighting properties
* **Toon Ramp:** a toon ramp texture to use for the lighting function. The wrap mode of the texture should be set to clamp to avoid lighting artifacts.
* **Toon Contrast:** controls how bright the lighter parts of the toon ramp should be. Higher values mean that the white parts of the toon ramp are brighter. Darker parts are not affected as much. Default 0.5.
* **Toon Ramp Offset:** shifts the toon ramp texture left or right. Useful for non-centered ramps.
* **Intensity:** the intensity of the albedo. The albedo color is multiplied by Intensity. Default 1.3.
* **Saturation:** the color saturation of the albedo. 0 means greyscale, 1 is regular. Above 1 is over-saturated and will cause a gain in intensity. Default 1.
* **Direct Lighting Boost:** Affects the contribution and intensity of all direct lights (all realtime lights). Default 0.8.
* **Indirect Lighting Boost:** Affects the contribution and intensity of the ambient lighting (all baked lights). Default 1.3.
* **Toon Ramp Tinting:** Highly experimental. Can help make colors look less washed out on black-and-white toon ramps. Uses an implementation of Photoshop's soft blend function. Can be expensive on older or mobile GPU's.
* **Fallback Light Direction:** If the ambient lighting is absolutely flat (or nonexistent) and no dominant light direction can be found, this fallback direction is used instead.
* **Ramp Masking:** Enables ramp masking feature. Adds up to 4 extra ramp and intensity values for different areas of the material. For more information, see the Toon Ramp Masking page.

**Additive Ramp Mode:** Which additive ramp mode to use.
* None: The regular toon ramps are used.
* Additive Only: All realtime lights use the Additive Ramp texture, except the most important realtime directional light.
* Always: All realtime lights use the Additive Ramp texture.

Additive ramps will always override other toon ramps, even those defined in ramp masking. When additive ramping is used, the regular toon ramp is only used for the base lighting from the environment.

The "Additive Only" option generally looks the best, but can cause very slight popping when a lot of very bright realtime directional lights are present. The "Always" option will not do this, but the non-additive ramps will be less pronounced when using this mode.

* **Additive Ramp:** The ramp texture to use for additive ramping. This should generally always be a black-and-white ramp that ends in pure black.

### Outline properties (outline shader only)
* **Outline Width:** The width of the outlines. Actual width can vary wildly based on model export settings and scale, so this value might need tweaking. Default 1.
* **Outline Texture:** The texture and color tint to use on the outlines. Set this to your main albedo texture with a near-black or gray tint to get outlines that are softly tinted to your model's color, or leave the texture blank to have solid-colored outlines.
* **Alpha Affects Width:** If enabled, the alpha value of the outline texture modifies how wide the outlines should be in that area. Can be used to taper off outlines on hair or get rid of artifacts.
* **Screenspace Outlines:** If enabled, outlines will always appear the same size, regardless of how close or how far away you are. Supports clamping settings to ensure the outlines don't get too small from up close, or comically large from a distance.
* **Outline Mode:** Supports Normal or Outer Only. Normal outlines are regular outlines. Outer Only uses the stencil buffer to only render the outlines on the outer edges of the model. This can help prevent artifacts on the face, or can add stylistic effect.

### Metallic properties
* **Metallic Mode:** Which metallic mode to use (None, Metallic, Specular). Corresponds to either No Metallic, Metallic or Specular workflows.
* **Metallic Map:** Metallic workflow only. Defines the metallicness and smoothness of the material. This metallic map is compatible with Standard's metallic maps, meaning it uses the Red channel for Metallic and Alpha for Smoothness. Also supports multiplier sliders to increase or decrease the metallic/smoothness values.
* **Specular Map:** Specular workflow only. Defines the specular color, specular strength and smoothness of the material. Brighter specular maps result in more strength. Alpha affects Smoothness. Also supports Smoothness slider and HDR color tint.

### Matcap properties
* **Matcap Mode:** Whether matcaps should be enabled, and whether they should be Additive (spa) or Multiply (sph). In additive mode, the sampled matcap result is simply added on the albedo. In multiply mode, the albedo is multiplied by the sampled matcap. Supports MMD "sphere textures" (spa for additive, sph for multiply).
* **Matcap Texture:** The Matcap texture to use.
* **Matcap Strength:** How strong the Matcap effect should be. Default 1.

### Rimlight properties
* **Rimlight Mode:** Which rimlight mode to use (Off, Add, Mix). In Add mode, the rimlight color is added onto the albedo. In Mix mode, the rimlight color is mixed in with the albedo.
* **Rimlight Texture:** A texture map and a color tint that defines which color the rimlight should be on various parts of the surface. Alpha affects rimlight strength. Lower alpha values are recommended.
* **Rimlight Width:** The width of the rimlight effect. As this value decreases, the rimlight gets less intense on surfaces that are facing the camera, and becomes more noticeable on grazing angles.
* **Invert Rimlight:** If enabled, the rimlight value is instead inverted, meaning that rimlights get more intense as surfaces are facing the camera.

### Misc properties
* **Detail Normal Map:** A detail normal map with Scale property. Supports Tiling and Offset that is separate from all the other textures. Can be combined with regular normal maps.
* **UV Map:** Which UV Map to use for the detail normals (UV0 or UV1). Keep in mind that if UV0 is used, the tiling and offset values from the Main section is pre-applied. If you want different tiling/offset values for the detail normals, you have to undo this tiling and offset transformation in the Misc section.
* **Alpha To Coverage:** Enables alpha to coverage, which is basically anti-aliased cutout using MSAA, making the cutout look smoother and also behave better from a distance. When using this feature, you should enable "Mipmaps preserve coverage" in the main texture's import settings.