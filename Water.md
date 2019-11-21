# Setting it up graphically
Included is a default water shader, Journey/JourneyWater2. It also includes some textures for use with these. You can find an example material in the "Shaders" folder.

![Where's Color2?](https://i.imgur.com/2VWU0ys.png)

Options:
* Texture

The texture the water uses. Recommended to be gray scale.
* Offset Texture

Could be considered the "wave" texture. Grayscale image that determines how the waves are rendered.
* Color1

Tints the waters color. Can utilize HDR to make the water brighter, since the default texture is rather dark.
* Alpha

Used to determine alpha blending in "low" quality mode.
* Waveyness

Affects intensity of the waves.

You may need to change the tiling of the textures to adjust the scale of the texture for your model. Just using the default Unity plane is usually enough, but more complex geometry may require more complex water to fill it in. It is generally recommended to set the offset texture's tiling to be a bit larger than the texture's tiling.

# Setting it up for gameplay

Create a collider for your water, and set the object's layer to "Water". Ensure the collider is set to be a trigger. That is all that's necessary for Sonic to properly interact with it.

If you want your water to tint the camera while it's inside of it, also attach a "Water Tint" component to it. The X Y and Z components of the "Color Tint" variable on it correspond to R, G, and B values, and will tint your screen by multiplying the color on it by those values. Ex. if you want your screen to become more greenish blue, you may set it to the following

![](https://i.imgur.com/EcgNwNP.png)

Included in LevelEditor/Examples is an example water object. You may reference it if you need further verification on something.