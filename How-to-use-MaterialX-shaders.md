Consider, as example, the following robot model.

<img width="906" height="819" alt="image_001" src="https://github.com/user-attachments/assets/4b0c0e86-b68e-444b-a759-d84f1ecae7aa" />

This is model from the game. We will recreate from scratch the simple shader, which use textures for this model.

Before we start, some prepare steps. At first, switch shading model to OSL. It's because MaterialX shader nodes translated into osl-shaders and in fact Cycles render this osl-shader.

<img width="356" height="582" alt="image_002" src="https://github.com/user-attachments/assets/6858ac3d-2627-47d8-9644-9e43046f501b" />

At second, you need the addon [MaterialXSI](https://github.com/Tugcga/MaterialXSI). It contains all built-in MaterialX nodes.

Ok, we a redy to construct the shader tree. This tree should use only MaterialX nodes, no other are not allowed. It's bacause to convert the shader tree into osl-shader it use built-in MaterialX functionallity. So, it understand only what it understand, nothing more.

Start by adding Surfacematerial node. It's the root node, where the MaterialX shader is start. And connect it to the material port of the root material node. Does not delete DiffuseBSDF node. It will used for fallbacks, if something go wrong and MaterialX will be fail to compile osl-shader.

<img width="532" height="301" alt="image_003" src="https://github.com/user-attachments/assets/b83f698c-8ee4-4cff-961d-a61481840251" />

The shader may start either from this Surfacematerial node or from Lama Surface. But Lama Surface is a part of special Lama family of nodes. Skip it, for simplicity.

Next add Surface node, and connect it to the Surfaceshader port. This node geather different aspect of the surface shader: how the surface looks (Bsdf), how it illuminate the light (Edf) and transparency (Opacity).

<img width="451" height="196" alt="image_004" src="https://github.com/user-attachments/assets/52fcc77b-a174-4a63-bbe0-835f9e16b82f" />

Next define the main diffuse layer of the shader. Add Oren Nayar Diffuse Bsdf node and connect it to Bsdf port of the Surface node.

<img width="690" height="187" alt="image_005" src="https://github.com/user-attachments/assets/0aa5ddb8-9d21-4d93-a355-124990ea16c3" />

For now it at least works. Not interesting, but wait a time.

<img width="912" height="817" alt="image_006" src="https://github.com/user-attachments/assets/9a0c13ae-c877-4e9c-b71c-ab326e1ac8a4" />

Next we should assign an image texture to this diffuse layer. Add Image Color3 node and select the albedo texture.

<img width="942" height="282" alt="image_007" src="https://github.com/user-attachments/assets/7eb7a22e-712c-4265-9cbc-b6d066be3332" />

But before it works, we should define UV-coordinates. And here is a terminolofy problem. In MaterialX there is a node Textcoord Vector2, which get required uv-channel. But it works for non-osl shaders. In OSL u and v channels are not texture coordinates, it,s baricentric coordinates of each triangle. S, for OSL we need another approach. We can get uv-coordinates by using geometry bproperties. So, add Geompropvalue Vector3 node, and define property name geom:uv. We need vector3 version, instead of Vector2, because in Cycles uv-coordinates stored in this form.

<img width="367" height="478" alt="image_008" src="https://github.com/user-attachments/assets/859f5148-a1a0-4049-9ea9-eee797f2fab9" />

Next convert it to Vector2 by using Convert Vector3 Vector2 node. Connect it to Texture Coordinates port of the Image Color3 node.

<img width="750" height="272" alt="image_009" src="https://github.com/user-attachments/assets/1fc6b00c-b3d5-4665-a471-da2979c3322b" />

And now the texture is visible.

<img width="827" height="442" alt="image_011" src="https://github.com/user-attachments/assets/8b746f6a-0970-4f6d-84bf-ec3883de6b6f" />

