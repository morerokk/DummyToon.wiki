## Overview
This package includes 4 additional mobile-friendly shaders, which are designed to be _very_ light on both CPU and GPU performance. As a result, they might lack a lot of features present in the regular shaders.

![The property window for the "Mobile/Toon Ramped" shader.](https://user-images.githubusercontent.com/5961617/89102703-f518e680-d40b-11ea-9583-3b083a61ee07.png)

There are 4 variants included:
* **Mobile/Toon Sharp:** The lightest shader. Uses a sharp cutoff point which looks similar to sharper toon ramps.
* **Mobile/Toon Ramped:** Uses a toon ramp texture to control lighting.
* **Mobile/Toon Ramped (Vertex Lit):** Similar to Toon Ramped, uses a toon ramp to control lighting. All lighting is calculated per-vertex, making sharper ramps impossible but ends up using less texture samples.
* **Mobile/Toon Matcap:** Uses a matcap to control lighting.

These variants are all compatible with shader model 2.0 and up, with the exception of the vertex-lit shader. This shader needs the target platform to support explicit LOD sampling.

## Guess Light Direction
Like the regular toon shader, the mobile shaders have the ability to "guess" the light direction and light color purely from the ambient lighting, allowing you to have _zero_ realtime lights in your scene and still have toon shading. However due to performance constraints, the mobile shaders cannot branch, and therefore the presence of any realtime directional lights must be known beforehand.

The material property "Guess Light Direction" can be toggled on or off, depending on whether your project has realtime directional lights in the scene or not. If enabled, any directional light data is always ignored and the shader will use the ambient values instead.

If your project has some scenes or areas with a directional light and some without, there is another option available. By enabling the global `_GUESSLIGHTDIR_GLOBAL_ON` shader keyword from script, the light direction will always be guessed. If you choose this approach, make sure your materials have the "Guess Light Direction" property disabled. Disabling this keyword from script will make the shader use directional light values again. This keyword can also be toggled on a per-material basis from script, instead of globally.

## Realtime lights
To save on both CPU and GPU performance, this shader completely lacks a `ForwardAdd` pass. As a result, Unity will automatically treat any realtime point and spotlights as vertex lights or SH, which are handled by the shader. This ensures that only one render pass is ever performed.

The shader still features a Shadowcaster pass, for realtime shadows support. Note that the mobile shaders do not support receiving realtime shadows at this time.