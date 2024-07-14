Sycles addon with the version 2.2 and above supports the light linking feature of the Cycles render engine. This feature allows to exclude specific scene elements from the lighting (as illumination and shadows).

As an example, consider the simple scene: plane and several balls

![img_01](https://github.com/user-attachments/assets/53b0e74c-f49c-4bdf-a28b-2be3f95830fe)

This is a render result

![img_02](https://github.com/user-attachments/assets/14868a9c-e57b-4841-a832-137ecf5f6fda)

We would like to highlight the central sphere by red light. So, create the spot light with red color

![img_03](https://github.com/user-attachments/assets/59ad4072-d99a-4038-a516-b80141671182)

Render it

![img_04](https://github.com/user-attachments/assets/70c30553-1e18-41ec-bd08-dcf2045910cb)

It's not what we would like.

Create two groups. The first group contains all geometry except the central sphere. Call this group ```geometry```

![img_06](https://github.com/user-attachments/assets/5fc0d4bb-50a1-4793-a9b2-45fbf8eea436)

Also create the second group, which contains all objects from the scene. Call it ```scene```

![img_09](https://github.com/user-attachments/assets/08dfbe2d-cda6-43fe-b7f5-7c339f255e91)

The first group ```geometry``` contains objects which should be excluded from the lighting of the spot light. The second group contains all objects, which should be excluded from the shadowing of the spot light.

Add to the spot light the property ```CyclesLightLinking```

![img_05](https://github.com/user-attachments/assets/9c0e617f-bc01-4d18-aadc-b0ab1099de49)

This property contains two fields: ```Light``` and ```Shadow```. Select for the light group the group ```geometry```, and for the shadow group - ```scene```. Render it

![img_11](https://github.com/user-attachments/assets/24a13fdc-3ea0-4aeb-b603-897170095127)

So, no additional shadows from the red spot light, and no additional light on spheres, except the center one. As it should be.





