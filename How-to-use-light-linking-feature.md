The Sycles addon, version 2.2 and above, supports the light linking feature of the Cycles render engine. This feature allows you to exclude certain scene elements from the lighting).

As an example, consider the following simple scene: plane and several spheres.

![img_01](https://github.com/user-attachments/assets/53b0e74c-f49c-4bdf-a28b-2be3f95830fe)

This is a render result.

![img_02](https://github.com/user-attachments/assets/14868a9c-e57b-4841-a832-137ecf5f6fda)

We would like to highlight the central sphere with red light. So, create the spot light with red colour.

![img_12](https://github.com/user-attachments/assets/8176a89e-608f-4206-8a68-5f1ccddd6040)

Render it.

![img_04](https://github.com/user-attachments/assets/70c30553-1e18-41ec-bd08-dcf2045910cb)

It's not what we would like.

Create two groups. The first group contains all geometry except the central sphere. Name this group ```geometry```.

![img_06](https://github.com/user-attachments/assets/5fc0d4bb-50a1-4793-a9b2-45fbf8eea436)

Create a second group containing all the objects in the scene. Name it ```scene```.

![img_09](https://github.com/user-attachments/assets/08dfbe2d-cda6-43fe-b7f5-7c339f255e91)

The first group, ```geometry```, contains objects that should be excluded from the spotlight's illumination. The second group ```scene``` contains all objects that should be excluded from the shadow of the spotlight.

Add the ```CyclesLightLinking``` property to the spotlight.

![img_05](https://github.com/user-attachments/assets/9c0e617f-bc01-4d18-aadc-b0ab1099de49)

This property has two fields: ```Light``` and ```Shadow```. Select the group ```geometry``` for the light group and ```scene``` for the shadow group. Render it.

![img_11](https://github.com/user-attachments/assets/24a13fdc-3ea0-4aeb-b603-897170095127)

So no extra shadows from the red spotlight and no extra light on the spheres, except for the centre one. As it should be.





