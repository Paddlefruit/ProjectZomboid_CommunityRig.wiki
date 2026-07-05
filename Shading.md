The rig allows you to choose how the model is shaded inside of Blender. You can choose from an emission shader, a basic PBR shader, or you own custom shader group, as well as allowing you to choose how textures are interpolated.

Editing any of these properties will be reflected on all existing models attached to the rig.

## Emission Shading (Unshaded)

By default, the rig uses an Emission shader, which can be considered as 'unshaded'. It's similar to how it looks in game. 

>[!TIP]
>To have Blender roughly match the same color space that Project Zomboid uses, it is recommended to change Blender's color space to 'Standard' when using an Emission based workflow. The option can be found in the 'Color Management' panel in the 'Render' tab in the Properties Editor.
><img width="397" height="440" alt="ColorSpace" src="https://github.com/user-attachments/assets/0b8619f4-d67d-4100-9bc5-c261912b311b" />
><img width="540" height="270" alt="ColorSpaceExample" src="https://github.com/user-attachments/assets/0e6f116e-fa4d-4130-8c76-06343cd0f008" />


You can edit the strength of the emission shader, which can be used to indicate if the character is in a darker or a brighter area.

<img width="720" height="430" alt="EmissionShader" src="https://github.com/user-attachments/assets/c1316a5e-a4e1-40db-aff6-cf8c1caa8a0e" />

## PBR Shading

<img width="720" height="430" alt="PBRShader" src="https://github.com/user-attachments/assets/48cefd2f-ea9a-402d-9343-4c76d020b284" />

## Custom Shading

<img width="720" height="430" alt="CustomShader" src="https://github.com/user-attachments/assets/6c27ef1c-6adc-4d4c-9cb7-8df997632433" />

## Texture Interpolation

You can select whether the textures used on the rig will use Linear interpolation or Closest interpolation.

<img width="540" height="270" alt="LinearInterpolation" src="https://github.com/user-attachments/assets/a7911b63-b015-481e-94bb-648301c4df9f" />

Linear Interpolation is:
* Smoothed
* What Project Zomboid uses
* Slightly ugly when closely zoomed in

Closest Interpolation is:
* Pixelated
* Better for close-ups