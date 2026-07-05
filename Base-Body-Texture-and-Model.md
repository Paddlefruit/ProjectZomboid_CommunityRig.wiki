## Model Sex

The Project Zomboid character model has two main modes: Male and Female. All clothing meshes have a male and female counterpart, there are different skin sets for male and female, there are different sets of hairstyles for men and women, etc.

This rig allows you to easily swap between the two sexes seamlessly at any point. It will automatically hide the respective models and options of whatever sex is NOT used. 

You can choose whether to use the male or female model even without needing to parse the game's assets.

## Base Texture

If the game assets have not been parsed, the rig will default to the first male or female skin, depending on what sex is selected.

If the assets _have_ been parsed, you can change the 'skin set', which will do different things depending on what is selected:
### Human
  - Used for humans and zombies
  - Can select the skin tone, the level of zombification, and whether to use chest hair (if male) or stubble
  - Uses body damage and body clothing textures
   <img width="720" height="430" alt="HumanSkins" src="https://github.com/user-attachments/assets/f5e01741-23e6-4044-aaba-e0a3900f1c12" />
   <img width="720" height="430" alt="ZombieSkins" src="https://github.com/user-attachments/assets/343e42d4-1b24-454c-bb07-e2debb98c448" />


### Skeleton
  - Used for the decaying corpses you can see in game
  - Replaces the human model with the skeleton model, respective of the selected sex
  - Doesn't use body damage or body clothing textures
  - Can choose between the normal skeleton, the burned skeleton, or the muscular skeleton texture
  <img width="720" height="430" alt="SkeletonSkins" src="https://github.com/user-attachments/assets/2c363d5e-7af1-4291-80b7-dc375656fdb1" />

### Mannequin
  - Used for the mannequins you can see in storefronts in game
  - Can't have body or zombie injuries, but can be dirty or bloody
  - Uses body clothing textures
  - Can choose between the white mannequin and the black mannequin
  <img width="720" height="430" alt="MannequinSkins" src="https://github.com/user-attachments/assets/9f1c748a-0d18-4941-9d0c-08009f4a0307" />


### Scarecrow
  - Used for the scarecrows you can sometimes see in fields and gardens in game
  - Can't have body or zombie injuries, but can be dirty or bloody
  - Uses body clothing textures
  - Unchangeable texture
  <img width="839" height="502" alt="ScarecrowSkin" src="https://github.com/user-attachments/assets/775950c7-0c0b-467b-bbea-3f7080215750" />


