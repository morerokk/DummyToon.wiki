Toon Ramp Masking is a feature that allows you to use up to 4 different toon ramps on the same material. This can help cut down on material counts on your character models, freeing up some CPU time.

It can be enabled under the Toon Lighting settings like this:
![Expanded Toon Lighting Settings](https://user-images.githubusercontent.com/5961617/77606082-e29b1780-6f16-11ea-86c9-913589f154af.png)

Let's take our example model. A toon ramp suitable for clothing has been applied to the model. Unfortunately this toon ramp doesn't work all too well on the skin.
![A clothing ramp being used on the whole mesh at once](https://user-images.githubusercontent.com/5961617/77606291-6228e680-6f17-11ea-8528-83d210db53a1.png)

Let's fix this. The first step is to make a suitable mask texture. The best way to do that is to make a copy of the existing albedo texture. If a part of the mesh should use the default toon lighting ramp and settings, turn it entirely black. If a part of the mesh should be different from the rest, give it a unique color, choosing from either red, green or blue. The end result will look something like this:

![The toon ramp mask.](https://user-images.githubusercontent.com/5961617/77606469-e1b6b580-6f17-11ea-9aa9-7b40992c3583.png)

Now populate the red, green and blue areas with different toon ramps and intensity settings as desired. Success! The model now looks like this:
![The newly fixed model](https://user-images.githubusercontent.com/5961617/77606797-d44dfb00-6f18-11ea-9ac5-adfb15a1012a.png)

![The shader settings used](https://user-images.githubusercontent.com/5961617/77606846-f21b6000-6f18-11ea-8c41-198e001f208e.png)

_Note: enabling the Toon Ramp Masking feature results in a bit of branching in the shader. While this feature cuts down on drawcalls and improves CPU performance, it results in a little bit more strain on the GPU. The performance impact on the GPU is extremely small on modern GPU's, but mobile platforms might experience problems._