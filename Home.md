# Ambient lighting for PBR materials

The goal here is to be able to have ambient lighting (understand light from the environment map) for physically based rendering materials, using the Cook-Torrance model. The specular-roughness approach has been chosen over the metalness-glossiness approach, as I believed the content creation process would be simpler for a non artist like myself.

## Environment map preconvolution

The scene's environment map is integrated several times for different roughness values using the Cook-Torrance. These roughness values are linearily distributed for now but more integration should be done for low roughnesses. The several 2D textures generated are then stored in a 3D texture.

![Convoluted environment map](https://user-images.githubusercontent.com/1496335/29363023-94a9db3c-828e-11e7-87ec-7ae1c25f89a0.jpg)