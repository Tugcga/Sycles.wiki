Consider the following simple geometric scene.

<img width="812" height="399" alt="img_001" src="https://github.com/user-attachments/assets/9f3739d5-2df6-4598-a5a2-adbe9293ff5a" />

Select the camera and add a ```CyclesCamera``` property.

<img width="553" height="373" alt="img_002" src="https://github.com/user-attachments/assets/b80dcc4b-58f4-4466-a476-3dc98c5bba6a" />

Next, we need an OSL shader for the camera. We will use the simple example from the Blender documentation.

```
shader perspective_camera(
    float focal_length = 90.0 [[ float sensitivity = 0.2, float min = 0 ]],
    output point position = 0.0,
    output vector direction = 0.0,
    output color throughput = 1.0) {
  vector sensor_size;
  getattribute("cam:sensor_size", sensor_size);

  point Pcam = camera_shader_raster_position() - point(0.5);
  Pcam *= sensor_size / focal_length;
  direction = normalize(vector(Pcam.x, Pcam.y, 1.0));
}
```

Save this code in any file with the extension ```*.osl``` (e.g., ```camera.osl```).

Next, set the camera Type to ```OSL``` and select this OSL file.

<img width="350" height="365" alt="img_003" src="https://github.com/user-attachments/assets/9e13eb96-c404-4348-ad68-d85cdb2bcb1e" />

A new ```OSL``` tab appears in the PPG. It contains all the input parameters of the shader. In our case, there is only one float parameter, ```focal_length```.

<img width="346" height="198" alt="img_004" src="https://github.com/user-attachments/assets/1f921b62-a903-45bc-95a3-e03cbd7c0916" />

That's all we need. Now render the view from the camera.

<img width="629" height="401" alt="img_005" src="https://github.com/user-attachments/assets/1243e491-3f79-4c99-a7bc-6a69c0053912" />

It uses the shader's focal length parameter instead of the native camera parameters. That is why the preview perspective does not coincide with the rendered one.

Tweak the value of the ```focal_length``` parameter; the rendered view changes accordingly.

<img width="935" height="391" alt="img_006" src="https://github.com/user-attachments/assets/7f6fd6a3-8246-427c-8847-2d04cac3baaf" />

The ```Reparse Parameters``` button is required when the OSL shader code is changed and parameters are added or deleted. It then reparses the shader parameters and creates a new list of values.