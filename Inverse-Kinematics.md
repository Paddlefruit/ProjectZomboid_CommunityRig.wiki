This rig features a robust inverse kinematics system that offers several options for the animator to use.
Each limb can be individually switched to use Forward Kinematics or Inverse Kinematics, and IK controls can specify their parents for more in depth animating.

<img width="706" height="529" alt="IKPanel" src="https://github.com/user-attachments/assets/43467140-449c-4a5b-bccc-ac19932aca7f" />


## Forward Kinematics

Forward kinematics poses the limb from start to the end. BY default, the arms are in forward kinematics. The controls look like this on the arms and the legs (but note that the colors are different on each side):

<img width="606" height="262" alt="ArmFKControls" src="https://github.com/user-attachments/assets/3ddf7cf4-c105-4097-83cc-00d2969fa161" />

<img width="263" height="594" alt="LegFKControls" src="https://github.com/user-attachments/assets/d0e64955-9a3f-42cd-883e-09e8c81d5c99" />

The FK controls on the elbows and the knees (CTRL-ForearmFK and CTRL-CalfFK) have constraints on them that disallow them to rotate beyond what they reasonably could in real life.

<img width="680" height="406" alt="FKRotation" src="https://github.com/user-attachments/assets/7ab662ea-a454-42fa-85c6-20891f9233eb" />

## Inverse Kinematics

Inverse kinematics poses the limb by specifying a position that the limb should end at, and a position that it should bend towards. By default, the legs are in inverse kinematics. The controls look like this on the arms and the legs (but note that the colors are different on each side):

<img width="584" height="314" alt="ArmIKControls" src="https://github.com/user-attachments/assets/422b8e76-9908-47ac-8669-dfd0874faaf6" />

<img width="366" height="241" alt="LegIKControls" src="https://github.com/user-attachments/assets/e21b0ea4-0dd8-490d-a16e-2b0665d4d551" />

<img width="680" height="406" alt="IKRotation" src="https://github.com/user-attachments/assets/f535d6fa-bd31-40a1-a91c-cd98a37ec04e" />

### IK Control Parenting

You can specify the parent for every limb IK control and IK pole target (where the knee/elbow points towards)

By default, the main IK control and the IK pole target are parented to CTRL-Root. This can have some fun interactions when moving CTRL-Pelvis around:

<img width="680" height="406" alt="IKRootParent" src="https://github.com/user-attachments/assets/115684b9-7922-465a-92c5-1b614eba508f" />

All of the IK controls can be parented to CTRl-Pelvis:

<img width="680" height="406" alt="IKPelvisParent" src="https://github.com/user-attachments/assets/d907ddbc-0a4e-4029-abe6-2e9d07982578" />

The arm IK controls can be parented to CTRL-Chest:

<img width="680" height="406" alt="IKChestParent" src="https://github.com/user-attachments/assets/6cc20107-9972-4920-9429-2db1907b1819" />

It is also possible to make the IK controls have no parents at all:

<img width="680" height="406" alt="IKNoParent" src="https://github.com/user-attachments/assets/79fcd02d-7b5c-41b8-a1e1-85000a2969c0" />

There are two additional parenting options specifically for the IK pole targets. They can be parented to their corresponding IK control:

<img width="680" height="406" alt="IKPoleControlParent" src="https://github.com/user-attachments/assets/47eecaf8-9d83-4344-b10c-f39e5ca906f0" />

Or they can be parented to the calculated position of the middle of the limb (the knee or the elbow). This is the trickiest mode to handle, but if you are confident in your abilities you can have less overall keyframes in your animations.

<img width="680" height="406" alt="IKPoleElbowParent" src="https://github.com/user-attachments/assets/9134a8b8-0e17-4b70-95dc-981368bcb42f" />

There are also two settings for quickly assigning the parent type for all of the respective controls, instead of needing to manually set them all.

## IK / FK Snapping
This rig allows you to 'snap' between the two kinematics systems; for example, you can pose the left arm in forward kinematics, press the 'Snap IK to FK' button in the rig UI, and then the inverse kinematics controls will position themselves to match the position of the forward kinematics control

<img width="680" height="348" alt="IKFKSnap" src="https://github.com/user-attachments/assets/7106dd2e-3550-4394-aba8-8b7a571f880b" />

If 'Auto Switch Kinematics on Snap' is enabled, the IK/FK toggle will automatically switch to whatever kinematics context was snapped to.

If 'Auto Key Snaps' is enabled, a keyframe on the current frame and one on the previous frame will be added that instantly perform the transition in the animation. 