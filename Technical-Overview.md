## Technical Overview
The shader works by running a core lighting function over each realtime light. But before that happens, this lighting function is also run over the ambient lighting. Essentially, the ambient lighting itself is being treated as a light. This ensures that all the toony lighting effects are clearly visible, even in scenes that completely lack realtime lighting.

![The default sphere with the default settings applied](https://user-images.githubusercontent.com/5961617/78160558-6dfb3800-7444-11ea-9d5e-0c0cf128d07f.png)

First, the main texture is sampled, multiplied by the color tint property, and then multiplied by the current "Intensity" property value. This value is used as albedo for the various lighting functions. A "base" color is calculated by simply multiplying the albedo value with the ambient light color. The ambient light color includes SH and vertex lights only. The SH is sampled from a flat (0,0,0) direction to maintain a flat toony look.

Next, the core lighting function is run over the ambient light levels. A dominant light direction is calculated by the SH values, and the light color is substituted by the ambient flat SH. This is added on top of the existing color.

If there is a realtime directional light present in the ForwardBase pass, the ambient light direction may instead point towards this realtime directional light, unless the SH direction is too far away from the light direction. This is because the ambient light direction is not considered to be entirely accurate. In outdoor scenes with Mixed Lights, this feature helps prevent any effects where the light appears to be coming from two slightly different directions, making sharper ramps look bad.

The core lighting function is then run again for each realtime light that comes afterwards. This includes the realtime directional light included in the ForwardBase pass (if it exists).

## The lighting function
The lighting function is a simple ndotl. The dot product of the surface's normal direction and the light direction is calculated, and then remapped from (-1,1) to (0,1). The toon ramp texture is sampled, using the dot product as UV's.

The albedo is then multiplied by the light color, the sampled ramp texture color, and the current toon contrast value. This value is added on top of the existing value.

## Special effects
There are some "special effect" features included in the shader, such as Matcaps and Rimlight. These are treated as part of the albedo. This means they are subjected to the same lighting. The only exception is Metallic and Specular, which is entirely Unlit (just like Standard).