Consider, for example, the following robot model.

<img width="906" height="819" alt="image_001" src="https://github.com/user-attachments/assets/4b0c0e86-b68e-444b-a759-d84f1ecae7aa" />

This is a model from some game assets (from which game?). While MaterialX contains several universal uber-shaders (Standard Surface, Open PBR Surface, GLTF PBR, USD Preview Surface, Disney Principled), we will recreate a simple shader from scratch and use textures from the game.

Before we start, there are some preparatory steps. First, switch the shading model to OSL. This is because MaterialX shader nodes are translated into OSL shaders, and Cycles actually renders this OSL shader.

<img width="356" height="582" alt="image_002" src="https://github.com/user-attachments/assets/6858ac3d-2627-47d8-9644-9e43046f501b" />

Second, you need the add‑on [MaterialXSI](https://github.com/Tugcga/MaterialXSI). It contains all built‑in MaterialX nodes, all of which have the prefix MX.

Okay, we are ready to construct the shader tree. This tree should use only MaterialX nodes; no other nodes are allowed. This is because, to convert the shader tree into an OSL shader, it uses built‑in MaterialX functionality. So, it only understands what it understands - nothing more.

Start by adding a **Surfacematerial** node. It is the root node where the MaterialX shader begins. Connect it to the **material** port of the root material node. Do not delete the **DiffuseBSDF** node. It will be used as a fallback if something goes wrong and MaterialX fails to compile the OSL shader.

<img width="532" height="301" alt="image_003" src="https://github.com/user-attachments/assets/b83f698c-8ee4-4cff-961d-a61481840251" />

The shader may start either from this **Surfacematerial** node or from **Lama Surface**. But **Lama Surface** is part of the special Lama family of nodes; we will skip it for simplicity.

Next, add a **Surface** node and connect it to the **Surfaceshader** port. This node gathers different aspects of the surface shader: how the surface looks (**BSDF**), how it illuminates the light (**EDF**), and transparency (**Opacity**).

<img width="451" height="196" alt="image_004" src="https://github.com/user-attachments/assets/52fcc77b-a174-4a63-bbe0-835f9e16b82f" />

Next, define the main diffuse layer of the shader. Add an **Oren Nayar Diffuse BSDF** node and connect it to the **BSDF** port of the **Surface** node.

<img width="690" height="187" alt="image_005" src="https://github.com/user-attachments/assets/0aa5ddb8-9d21-4d93-a355-124990ea16c3" />

For now, it at least works. Not interesting yet, but wait a moment.

<img width="912" height="817" alt="image_006" src="https://github.com/user-attachments/assets/9a0c13ae-c877-4e9c-b71c-ab326e1ac8a4" />

Next, we should assign an image texture to this diffuse layer. Add an **Image Color3** node and select the albedo texture.

<img width="942" height="282" alt="image_007" src="https://github.com/user-attachments/assets/7eb7a22e-712c-4265-9cbc-b6d066be3332" />

But before it works, we should define UV coordinates. And here we run into a terminology problem. In MaterialX, there is a **Textcoord Vector2** node, which gets the required UV channel. But it works for non‑OSL shaders. In OSL, the **u** and **v** channels are not texture coordinates; they are the barycentric coordinates of each triangle. So, for OSL, we need another approach.

We can get UV coordinates by using geometry properties. So, add a **Geompropvalue Vector3** node and define the property name **geom:uv**. We need the Vector3 version instead of Vector2, because in Cycles, UV coordinates are stored in this form.

<img width="367" height="478" alt="image_008" src="https://github.com/user-attachments/assets/859f5148-a1a0-4049-9ea9-eee797f2fab9" />

Next, convert it to Vector2 using a **Convert Vector3 Vector2** node. Connect it to the **Texture Coordinates** port of the **Image Color3** node.

<img width="750" height="272" alt="image_009" src="https://github.com/user-attachments/assets/1fc6b00c-b3d5-4665-a471-da2979c3322b" />

And now the texture is visible.

<img width="827" height="442" alt="image_011" src="https://github.com/user-attachments/assets/8b746f6a-0970-4f6d-84bf-ec3883de6b6f" />

For this game model, there is an additional mix texture with roughness, metallic, and ambient occlusion packed into channels. We will multiply the diffuse color by the ambient occlusion. So, add the texture.

<img width="587" height="432" alt="image_011" src="https://github.com/user-attachments/assets/88e1ac7b-4c20-44ac-8c8d-cf3070f1b977" />

Split the color into channels using a **Separate3 Color3** node, then convert the B‑channel (which contains AO) into color using a **Convert Float Color3** node, multiply this color by the diffuse color using a **Multiply Color3** node, and finally connect the result to the **Color** port of the diffuse node.

<img width="1027" height="398" alt="image_012" src="https://github.com/user-attachments/assets/ab285fb5-18c1-4406-85e2-9122dfbaf645" />

Next, the metallic layer. Add a **Conductor BSDF** node. The metal color is defined by setting two values: **IOR** and **Extinction**. There is a special node that converts the color to these technical values. Use **Artistic IOR**, and connect the diffuse color to both the **Reflectivity** and **Edge Color** ports. Then pass the output ports to the conductor node.

<img width="928" height="418" alt="image_014" src="https://github.com/user-attachments/assets/173534ad-0d83-4191-856e-3bef95f4bb44" />

To mix the diffuse layer with the metallic layer, add a **Mix BSDF** node, connect the metallic output to **Fg**, the diffuse output to **Bg**, and the G‑color of the mask texture to **Mix**. Finally, connect this mix node to the **Surface** input.

<img width="1071" height="840" alt="image_015" src="https://github.com/user-attachments/assets/1668d557-33eb-4e27-acbb-143af525cd28" />

Next, roughness. It is stored in the R‑channel of the mask texture. But before it can be used, it requires some mathematical mapping. In fact, we will apply the formula ```(1 - v) * 0.5```, where ```v``` is the R‑channel of the texture. Add a **Subtract Float** node, set the first port value to ```1.0```, and connect the R‑channel to the second port. Then add a **Multiply Float** node, connect the first port to the previous value, and set the second port value to ```0.5```.

<img width="846" height="375" alt="image_016" src="https://github.com/user-attachments/assets/fcf0975a-f8e5-44ba-b689-175bb3d4cf98" />

The **Roughness** port in the conductor node is of type **Vector2**. So, convert our float value using a **Convert Float Vector2** node and connect the result to the **Roughness** port.

<img width="831" height="813" alt="image_017" src="https://github.com/user-attachments/assets/1c2b27a5-a3bc-4e47-8892-a3936980651a" />

Next, the normal map. Use an **Image Vector3** node and connect the previously used UV coordinates.

<img width="1014" height="395" alt="image_018" src="https://github.com/user-attachments/assets/a87ff5f9-6d55-4065-a85d-22cc6ac495bb" />

Add a **Normalmap Float** node and connect the **Vector3** output from the image node to the **In** port of this node. Then connect the **Out** port of the normalmap node to both **Normal** ports of the conductor and diffuse nodes.

<img width="1067" height="879" alt="image_019" src="https://github.com/user-attachments/assets/daf2b97e-0d66-4441-8f68-d121388c756f" />

The simple shader is finished. Add a little environment light.

<img width="1200" height="675" alt="tutorial_use_mx_Default_Pass_Main 1" src="https://github.com/user-attachments/assets/d55c23bf-0aa5-4ab0-8f00-c02810a602a3" />
