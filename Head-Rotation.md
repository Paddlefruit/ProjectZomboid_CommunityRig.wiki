## CTRL-Head and CTRL-LookPoint

<img align="right" width="720" height="453" alt="HeadRotation" src="https://github.com/user-attachments/assets/9a6eb369-d4b6-42ee-8eaa-8038a60df115" />

The rig can switch between two different modes of head rotation: manual or looking towards a point. By default, you need to rotate the circlet control around the head (CTRL-Head) to rotate the head. 

If you set 'Use Look Point' to 1.0, the head will instead track to CTRL-LookPoint, which looks like a yellow 6-axis shape in front of the head. Moving this control around will have the head face towards it.

<br clear="right" />

## Look Point Parenting
The parent of CTRL-LookPoint can be changed to the following:

<img align="right" width="720" height="453" alt="LookPointParent" src="https://github.com/user-attachments/assets/30c2a791-816f-4855-96db-d8619a38b6a4" />

* It can be parented to nothing, meaning it will not follow anything
* It can be parented to root, meaning it will follow CTRL-Root (which is the default behavior)
* It can be parented to the pelvis, meaning it will follow CTRL-Pelvis
* It can be parented to the chest, meaning it will follow CTRL-Chest

<br clear="right" />

<img align="right" width="720" height="453" alt="LookPointObject" src="https://github.com/user-attachments/assets/d0f910b3-8816-4c3f-9cd4-b2fe97766b85" />

### Look Point on Custom Object

There is an additional option called 'Object'. When selected, an additional option will appear letting you input any object in the current Blender scene. Once put in, the look point will copy the location of whatever object you select there.

<br clear="right" />

Values of 'Use Look Point' that are between 0.0 and 1.0 will blend between the two rotations.