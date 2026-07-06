## Root
<img align="right" width="599" height="270" alt="CTRL-Root" src="https://github.com/user-attachments/assets/0d84183d-3ee1-40fc-bacf-2605adc2113a" />

CTRL-Root is the 'base' of the character. All of the controls will follow along with this bone, unless dictated otherwise.

<br clear="right" />

>[!NOTE]
>Note that while moving CTRL-Root will __visually__ move the entire character in Project Zomboid, it will not __actually__ move the character's evaluated position. See the next section for how to properly do this.

## Translation Data
<img align="right" width="599" height="270" alt="CTRL-TranslationData" src="https://github.com/user-attachments/assets/2eaff684-85b2-4331-afdd-15727202ef35" />

In Project Zomboid, moving the 'Translation Data' means that your animation will perform in game movement. For instance, a walk animation will move the 'Translation Data' object forwards in front of the player, upon which the game will move them that much in the game.

<br clear="right" />

>[!TIP]
>Unless intended, it is best to make all interpolation on CTRL-TranslationData movement linear instead of Bezier.

Here is a simple animation that moves CTRL-TranslationData forward over 30 frames (1 second):

<img width="720" height="430" alt="TranslationDataMovement" src="https://github.com/user-attachments/assets/34bec782-4eae-4297-8346-0cc21415db99" />

And here is how Project Zomboid reads that animation and turns it into game movement:

<img width="720" height="430" alt="GameMovement" src="https://github.com/user-attachments/assets/b8f18157-d905-4ff8-b6ad-2eebff784290" />

(Note that there is no player input, the animation is moving the player on its own)

## Pelvis
<img align="right" width="432" height="350" alt="CTRL-Pelvis" src="https://github.com/user-attachments/assets/a920a730-b6db-4560-8f71-5c0cc5cf563f" />

CTRL-Pelvis is by default the 'core' of the character, and all of the other bones move alongside it. Extremely helpful when used along with inverse kinematics.

<br clear="right" />

<img width="720" height="430" alt="PelvisMovement" src="https://github.com/user-attachments/assets/5f080960-e581-43bb-ba41-d34647f7bbf9" />

## Spine / Chest
<img align="right" width="432" height="350" alt="CTRL-Chest" src="https://github.com/user-attachments/assets/8ea7595f-44ce-4286-8ea7-1699f2b73938" />

The main way to rotate the spine/torso is with CTRL-Chest, which looks like a green hyperbola near the shoulders/chest. Further adjustments can be made with the two 'CTRL-Spine' controls, but it is recommended only to use them when you really need to force a certain pose.

<br clear="right" />

<img width="720" height="430" alt="SpineRotation" src="https://github.com/user-attachments/assets/219a9a81-af7f-4914-90d4-bfc2966929bf" />

## Dress
The 'CTRL-Dress' bones exist to help automatically move the dress to be in between the legs, no matter the current rotations and positions of the legs. If need be, the controls can be adjusted on top of the automatic placement.

The dress controls can be parented to the legs (default behavior), to the root (meaning they will no longer move with the legs), or to nothing.
<img width="406" height="579" alt="CTRL-Dress" src="https://github.com/user-attachments/assets/b2e5aec3-ac2b-48d5-bd73-b8baebdceacc" />

<img width="680" height="406" alt="DressMovement" src="https://github.com/user-attachments/assets/df54dede-0df0-4be7-a633-dea846a11e7e" />

## Fingers
You can animate small movements in the fingers with these controls. Note that the Project Zomboid model doesn't necessarily do hand rotations vary well, so don't go overboard.

<img width="564" height="462" alt="CTRL-Fingers" src="https://github.com/user-attachments/assets/3692ac40-f911-4347-93e3-eb640f4fb83e" />


## Props
The 'Prop' bones are what Project Zomboid uses to attach things like weapons and items to the character model's hands. 

There are options to have the prop bones parented to the hands (default behavior), to the root, to nothing, or to optionally copy another object in the scene's location (see the look point section in [[Head Rotation]] for more details)

>[!NOTE]
>The rig currently does not support automatically adding weapons and the like to the player's attachments. For those who are more Blender savvy, look up how to parent a model directly to a bone in the meantime if you must have this behavior.

<img width="573" height="475" alt="CTRL-Prop" src="https://github.com/user-attachments/assets/65fc46a2-c346-4805-af2d-6f3d92d79709" />

## Backpack
CTRL-Backpack is used to move, as you may have guessed, the backpack. This is a fairly niche control, but can add some depth to more dynamic animations to make the backpack rustle around.

<img width="432" height="460" alt="CTRL-Backpack" src="https://github.com/user-attachments/assets/c1308b46-588b-418c-81a2-2c5bd1cff1f2" />

<img width="680" height="406" alt="BackpackMovement" src="https://github.com/user-attachments/assets/56d98e4e-ca0e-4e12-900f-9304fa19fdb6" />


