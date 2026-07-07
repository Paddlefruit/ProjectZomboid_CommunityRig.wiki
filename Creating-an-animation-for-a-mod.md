## Setup
### Framerate
Set the framerate of the Blender project you are animating in to 30 FPS (which is what the game uses). This option is found in the 'Output' tab in the Properties Editor, in the 'Format' subpanel.

<img width="474" height="288" alt="FPSLocation" src="https://github.com/user-attachments/assets/cdc6537b-cacf-41f9-80af-a6af8f7671a1" />

If your animations are animated at framerates lower or higher than 30 FPS, they will player slower or faster in game than they do in Blender.

### Creating an Action
In the Dope Sheet editor, select the Action Editor mode. Then, click the '+ New' button to create our action, and name it.

<img width="864" height="244" alt="ActionEditorPreAction" src="https://github.com/user-attachments/assets/60731c9a-1a5d-4285-8f71-22aaee184ada" />

>[!TIP]
>It is highly recommended to stick to the vanilla naming scheme for your animation named. For example, all animations for the player begin with 'Bob_', and all animations that the zombies use begin with 'Zombie_'. So, if you want to create an attack with a yoyo or something, name it 'Bob_AttackYoyo' or something similar.

Now, when you start creating keyframes on the rig, they will be stored in this action. 

After you have created your animation, see [[Exporting Animations]] for how to export the animations, and see [the rest of this modding wiki page](https://pzwiki.net/wiki/Creating_custom_animations) on how to implement them into your mod.