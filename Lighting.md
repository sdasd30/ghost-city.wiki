# Creating Lights

Right click the Hierachy, most likely on your left, and select "Light -> 2D". Then select the light type you want (Most likely Point Light)

![](https://cdn.discordapp.com/attachments/431245890355855372/926578763213443082/unknown.png)

This will create a point light

![](https://cdn.discordapp.com/attachments/431245890355855372/926579062305075241/unknown.png)

By default, lights won't light anything up.

You will need to set the sorting layers it can light in the inspector.

![](https://cdn.discordapp.com/attachments/431245890355855372/926579243297677392/unknown.png)

I recommend that you have it set to light backgrounds and objects.

![](https://cdn.discordapp.com/attachments/431245890355855372/926579476794601512/unknown.png)

It will now cast lights on backgrounds.

![](https://cdn.discordapp.com/attachments/431245890355855372/926579601763864686/unknown.png)


# Shadows

When you create an object, it is unlabled, and therefore not affected by lighting. You will need to set the sorting layer to the correct layer.
Most likely, it will be an object.

![](https://cdn.discordapp.com/attachments/431245890355855372/926580139809177650/unknown.png)

![](https://cdn.discordapp.com/attachments/431245890355855372/926580326480887838/unknown.png)


However, it won't cast any shadows, which might be what you want, but most likely you want some shadows.

![](https://cdn.discordapp.com/attachments/431245890355855372/926580685379092571/unknown.png)

To make an object cast shadows, you will need to give it a "Shadow Caster 2D" Script.

![](https://cdn.discordapp.com/attachments/431245890355855372/926581006687961119/unknown.png)

Then, on the light, you will need to set the "Shadow Intensity" slider up to a good value. (I recommend having it simply be 1, for fully hard shadows)

![](https://cdn.discordapp.com/attachments/431245890355855372/926581200238288906/unknown.png)

![](https://cdn.discordapp.com/attachments/431245890355855372/926581429830295622/unknown.png)

# Shadows from "Ground" Objects

You may notice that walls and floors (Labeled as Ground) don't cast shadows.

![](https://cdn.discordapp.com/attachments/431245890355855372/926581924284215366/unknown.png)

To fix this, go up to "Tools" and "Generate Shadow Casters" or "Generate Shadow Casters (Self Shadows)". Both works fine

![](https://cdn.discordapp.com/attachments/431245890355855372/926582543577407549/unknown.png)

![](https://cdn.discordapp.com/attachments/431245890355855372/926582679812583494/unknown.png)

This will break lighting, as it causes backgrounds to cast shadows on themselves. To fix this, you will need to delete the background objects shadow casters.

![](https://cdn.discordapp.com/attachments/431245890355855372/926583063473946674/unknown.png)
![](https://cdn.discordapp.com/attachments/431245890355855372/926583193962954782/unknown.png)

