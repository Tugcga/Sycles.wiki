In this small tutorial, we will create a displacement map for a sphere that turns it into a dodecahedron.

Okay, let's take a sphere and a dodecahedron.

<img width="884" height="632" alt="img_001" src="https://github.com/user-attachments/assets/75f64137-76de-4139-8260-e148ea54c28b" />

To make the dodecahedron invisible, add a ```CyclesMesh``` property and disable all visibility flags except ```Raycast```. This will make the dodecahedron invisible in the render but visible to raycasting.

<img width="939" height="388" alt="img_002" src="https://github.com/user-attachments/assets/7becb74d-696a-47e4-861c-a043ef66f55f" />

Assign an emissive shader to the sphere and start creating the shader tree.

Start by adding ```Geometry``` and ```Raycast``` nodes, and connect ```Position``` to ```Position``` and ```Normal``` to ```Direction```. This pair of nodes will measure the positive shift (along the normal) for displacement.

<img width="464" height="257" alt="img_003" src="https://github.com/user-attachments/assets/4000f2ee-04a0-4c91-8ef5-433ac0641e20" />

For the negative direction, create a vector ```(-1, -1, -1)```, multiply it by the ```Normal``` vector from the ```Geometry``` node, and connect the result to ```Direction``` on the second ```Raycast``` node. Also connect ```Position``` to ```Position```. This node will measure the distance along the direction opposite to the normal.

<img width="875" height="270" alt="img_004" src="https://github.com/user-attachments/assets/a91c5d62-50b9-4571-aa26-50d5c98e3cf6" />

Multiply the outputs ```IsHit``` and ```HitDistance``` for both ```Raycast``` nodes.

<img width="465" height="383" alt="img_005" src="https://github.com/user-attachments/assets/0c05c35a-acc6-4452-900f-d90c46fcd37a" />

Negate the result of the negative ```Raycast```, and combine the obtained values by taking a simple sum.

<img width="437" height="372" alt="img_006" src="https://github.com/user-attachments/assets/32f87656-95ac-4aed-9f37-22804913088e" />

Finally, add ```0.5``` to the result. This will shift all negative values into a positive interval. Connect it to the ```Emission``` color.

<img width="1117" height="380" alt="img_007" src="https://github.com/user-attachments/assets/7a948e25-ba96-4553-b04e-a1ae06d07c7c" />

Render.

<img width="808" height="678" alt="img_008" src="https://github.com/user-attachments/assets/575d0943-6885-41e1-9ba6-65cd9bb600a9" />

Unwrap the sphere.

<img width="1456" height="623" alt="img_009" src="https://github.com/user-attachments/assets/4e559afc-5e82-4c94-bde2-48d05fcd2800" />

Add a ```CyclesBake``` property to the sphere and define an ```EXR``` output file.

<img width="877" height="495" alt="img_010" src="https://github.com/user-attachments/assets/0324b9d1-ac77-44cf-9f7a-fa6ba1cf5c33" />

Bake the map; you should obtain something like this.

<img width="542" height="535" alt="img_011" src="https://github.com/user-attachments/assets/b9a9031b-0e8f-45d8-bfa1-18fdfcceef36" />

Solidify the boundary (using Photoshop, for example).

<img width="533" height="529" alt="img_012" src="https://github.com/user-attachments/assets/d37a8d83-5bab-46ed-8b59-bbbe5a2bc190" />

Okay, now apply this map as a displacement map. Create a copy of the sphere (or a new one, but it should have the same UVs). Assign a simple diffuse material. Add an ```Image``` texture, set the mode to ```Non-Color Data```, and connect it to the ```Displacement``` node.

<img width="1279" height="877" alt="img_013" src="https://github.com/user-attachments/assets/f97e0db2-32a5-4ab5-82f8-51547eab71e9" />

Add a subdivision.

<img width="878" height="446" alt="img_014" src="https://github.com/user-attachments/assets/f08103ca-1d5a-44a8-95ae-2410d7538d20" />

Render. It's a sphere.

<img width="579" height="550" alt="img_015" src="https://github.com/user-attachments/assets/54dad205-ca08-4152-9a10-5e4cbc05ff59" />





