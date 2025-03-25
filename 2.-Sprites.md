# Sprites in FoM

## Basic general knowledge

- A sprite is the image defining the appearance of an object in-game
- A sprite can be composed of multiple textures (e.g. animated objects). The different textures are called variants and can be differentiated thanks to the name of the texture.
  > Sprites with only a single texture will have a name ending with "_0". When a sprite has variants, they are named in ascending order. Its textures will end with "_0", "_1", "_2" and so on. The game uses the number of the variant to know when to use the texture, so be sure to not mix them up.
- Sprite textures should be in png format (haven't tried anything else)
- Sprites use padding (empty space around the texture) to ensure the correct placement of the object in game.
- Sprites can be found in the data.win file. You can access this file by using external tools like UndertaleModTool.
- Every sprites of the game for 0.11.7 have been compiled and organized by Shugar [here](https://cdn.discordapp.com/attachments/1274943515679391828/1284181137672896623/ShugarsOrganizedSprites0117.zip?ex=66eeece2&is=66ed9b62&hm=ec4b44ad0b2afcbf8ae415ecad333da2fe4c4a82b57003b28f6bb2558aa6647f&).
- Sprites shown on-screen have a hierarchy in the order in which they appear. It is called Depth (to be verified).

## Basic cosmetic knowledge

- A cosmetic has a set of sprites : 
  - At least one animationFiles. This is the "main" sprite (and its variants) that will be used on the player character. A cosmetic can have multiple animationFiles.
    > Here are the different category of animationFiles that cosmetic can use : torso, waist, hair_mid, hair_back, sleeve_left, sleeve_right, legs, back_gear, facial_hair, eyes, face_gear, head_gear, head_gear_back, (hair_front technically exist but is unused currently)
  - A ui icon. This is the sprite used in the inventory and journal to represent the cosmetic.
  - A ui outline. This is simply the ui icon but in white, with one more row of pixel all around.
  - A [lut](https://github.com/Garethp/Mods-of-Mistria-Installer/wiki/lut). This is the file that defines the possible color of your cosmetic in-game, aka the palettes.

Example with the Angel clip cosmetic : 
- the variant _10 of the animation file : ![spr_player_head_clips_angel_wing_head_gear_10](https://github.com/user-attachments/assets/064fa7e3-b034-43bb-a334-47c20723c847)
- the variant _11 of the animation file : ![spr_player_head_clips_angel_wing_head_gear_11](https://github.com/user-attachments/assets/c9155979-4bc8-4fbc-b8ef-6e927ab6bab4)
- the ui icon : ![spr_ui_item_wearable_head_clips_angel_wing_0](https://github.com/user-attachments/assets/d3ada1a5-5b2b-452c-8657-5f782355149d)
- the ui outline : ![spr_ui_item_wearable_head_clips_angel_wing_outline_0](https://github.com/user-attachments/assets/bc511432-3a60-4588-b0f8-a5714310bb4b)
- the lut (this long bar, yes) : ![spr_player_head_clips_angel_wing_lut_0](https://github.com/user-attachments/assets/0d66a0a5-ef35-4ef0-8403-c4e3d374945c)

