# Ambient lighting for PBR materials

The goal here is to be able to have ambient lighting (understand light from the environment map) for physically based rendering materials, using the Cook-Torrance model. The specular-roughness approach has been chosen over the metalness-glossiness approach, as I believed the content creation process would be simpler for a non artist like myself.

Here are some results:

<img src="https://user-images.githubusercontent.com/1496335/29388400-dfa90f80-82e4-11e7-86e8-2f4df8a02e92.jpg"  width="800" height="400"/>
<img src="https://user-images.githubusercontent.com/1496335/29388378-d1893790-82e4-11e7-9f08-e68cdec4a6f3.jpg"  width="400" height="400"/>
<img src="https://user-images.githubusercontent.com/1496335/29388379-d18e4d48-82e4-11e7-9f3c-e0bbfe331911.jpg"  width="400" height="400"/>
<img src="https://user-images.githubusercontent.com/1496335/29388385-d1b3ad7c-82e4-11e7-89af-bf1722835eae.jpg"  width="400" height="400"/>
<img src="https://user-images.githubusercontent.com/1496335/29388386-d1ba433a-82e4-11e7-84df-e28f126e1511.jpg"  width="400" height="400"/>

***

<img src="https://user-images.githubusercontent.com/1496335/29388401-dfdabc7e-82e4-11e7-8557-7b67ae3d5a6b.jpg"  width="800" height="400"/>
<img src="https://user-images.githubusercontent.com/1496335/29388381-d1962a2c-82e4-11e7-8ff9-ba18661acd7e.jpg"  width="400" height="400"/>
<img src="https://user-images.githubusercontent.com/1496335/29388382-d1a8a1b6-82e4-11e7-9e92-25afdf33fd30.jpg"  width="400" height="400"/>
<img src="https://user-images.githubusercontent.com/1496335/29388387-d1bdc8ac-82e4-11e7-8581-d091afefcbe9.jpg"  width="400" height="400"/>
<img src="https://user-images.githubusercontent.com/1496335/29388388-d1c5dede-82e4-11e7-9690-7e57e54811f2.jpg"  width="400" height="400"/>

***

<img src="https://user-images.githubusercontent.com/1496335/29388402-dfe1b0a6-82e4-11e7-8e18-87a879873918.jpg"  width="800" height="400"/>
<img src="https://user-images.githubusercontent.com/1496335/29388384-d1accc5a-82e4-11e7-9dc4-38e76b518b5b.jpg"  width="400" height="400"/>
<img src="https://user-images.githubusercontent.com/1496335/29388383-d1ac0c98-82e4-11e7-963f-a2e80a5c413a.jpg"  width="400" height="400"/>
<img src="https://user-images.githubusercontent.com/1496335/29388376-d183cf6c-82e4-11e7-9e89-36d9d7a8bfd4.jpg"  width="400" height="400"/>
<img src="https://user-images.githubusercontent.com/1496335/29388377-d1850742-82e4-11e7-89fc-e0a2fc6dfd12.jpg"  width="400" height="400"/>

## Environment map preconvolution

The scene's environment map is integrated several times for different roughness values using the Cook-Torrance. These roughness values are linearily distributed for now but more integration should be done for low roughnesses. The several 2D textures generated are then stored in a 3D texture.

![Convoluted environment map](https://user-images.githubusercontent.com/1496335/29363023-94a9db3c-828e-11e7-87ec-7ae1c25f89a0.jpg)
