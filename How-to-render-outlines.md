After Sycles 2.3.2 update it's possible to render outlines by using [this](https://archive.blender.org/developer/D7270) osl-shader node.

**Preparation:**
* Download the archive: [shaders.zip](https://github.com/user-attachments/files/21706099/shaders.zip). It contains ```node_outline.osl``` file with the code of the osl-shader, and ```cycOutline.xsirtcompound``` with Softimage shader compound
* Copy osl-shader into ```\Application\osl\``` folder inside any workgroup. Sycles addon search osl-shaders only at these folders
* Copy compound into ```\Data\RTCompounds\``` folder inside any workgroup

Now we are ready to render.

Activate OSL shader mode in the render settings.

<img width="347" height="535" alt="osl_tut_01" src="https://github.com/user-attachments/assets/aff9b83e-e23e-4eb8-b2a5-a6d68a9119c6" />

Make a scene with a cool 3d-model.

<img width="706" height="783" alt="osl_tut_02" src="https://github.com/user-attachments/assets/9c751be2-bf63-4a44-9ab6-23c3e45590a0" />

Assign the material with the following nodes and render.

<img width="849" height="868" alt="osl_tut_04" src="https://github.com/user-attachments/assets/ecea9256-430b-4981-b429-f369ff5975ec" />

So, ```cycOutline``` outputs the mask of the outline. Make white background, add a little ambient occlusion and add some mix with black outline color.

<img width="947" height="852" alt="osl_tut_05" src="https://github.com/user-attachments/assets/7b80e2bd-767f-4a32-a55b-4477c559871e" />




