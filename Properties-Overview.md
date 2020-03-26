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

### Outline properties (outline shader only)
* **Outline Width:** The width of the outlines. Actual width can vary wildly based on model export settings and scale, so this value might need tweaking. Default 1.
* **Outline Texture:** The texture and color tint to use on the outlines. Set this to your main albedo texture with a near-black or gray tint to get outlines that are softly tinted to your model's color, or leave the texture blank to have solid-colored outlines.
* **Alpha Affects Width:** If enabled, the alpha value of the outline texture modifies how wide the outlines should be in that area. Can be used to taper off outlines on hair or get rid of artifacts.
* **Screenspace Outlines:** If enabled, outlines will always appear the same size, regardless of how close or how far away you are. Supports clamping settings to ensure the outlines don't get too small from up close, or comically large from a distance.
* **Outline Mode:** Supports Normal or Outer Only. Normal outlines are regular outlines. Outer Only uses the stencil buffer to only render the outlines on the outer edges of the model. This can help prevent artifacts on the face, or can add stylistic effect.