## Getting started
To get started, import the latest release from the [Releases page.](https://github.com/HugoZink/DummyToon/releases) Apply the "Dummy Toon/Toon" shader to your material(s), or apply "Dummy Toon/Toon Outline" if you want outlines.

The material should come with all defaults set up already, including a default toon ramp. Once the material is applied, you can start tweaking the properties. [[Read the Properties Overview page to see what each property does.|Properties Overview]]

When first switching the shader, you will be greeted by the material inspector. Here you can change every property in the shader. Properties like Albedo and Normal Map can be carried over from other shaders, such as Standard.

![The material inspector](https://user-images.githubusercontent.com/5961617/77676382-896eca80-6f8e-11ea-8d8d-11f28acefbf1.png)

_Note: if you're switching from Noenoe, the shader will set up some of the default Toon Lighting values for you, instead of carrying them over. This is because some properties in Noenoe share similar names, but work differently._

Some properties have help buttons on the right-hand side. Click these to expand or collapse help boxes.
![An expanded help box for Toon Ramp Masking](https://user-images.githubusercontent.com/5961617/77678927-2ed76d80-6f92-11ea-902d-15ac91220683.png)

## Toon Ramps

The property that has the most impact is the toon ramp texture. You can select sharper or softer toon ramp textures to change the way the lighting looks. After choosing a toon ramp texture, tweak the intensity, saturation and toon contrast levels to your liking.

The shader comes with a few premade toon ramps already, but toon ramps from other sources will work just as well. The texture can be either a horizontal or a vertical toon ramp. The most important thing is that you have to set the texture's wrap mode to "Clamp" in the texture's import settings. The texture itself must be a horizontal or vertical toon ramp with the dark side on the left or the bottom.

For more information about the technical details, see the [[Technical Overview page. | Technical Overview]]