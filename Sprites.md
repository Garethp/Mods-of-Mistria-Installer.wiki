# Sprites in FoM

## Basic general knowledge

- A sprite is the image defining the appearance of an object in-game
- A sprite can be composed of multiple textures (e.g. animated objects). The different textures are called variants and can be differentiated thanks to the name of the texture.
  > Sprites with only a single texture will have a name ending with "_0". When a sprite has variants, they are named in ascending order. Its textures will end with "_0", "_1", "_2" and so on. The game uses the number of the variant to know when to use the texture, so be sure to not mix them up.
- Sprite textures should be in png format (haven't tried anything else)
- Sprites use padding (empty space around the texture) to ensure the correct placement of the object in game.
- Sprites can be found in the data.win file. You can access this file by using external tools like UndertaleModTool.
- Every sprites of the game for 0.11.7 have been compiled and organized by Shugar here (link).

## Basic cosmetic knowledge

- A cosmetic has a set of sprites : 
  - At least one animationFiles. This is the "main" sprite (and its variants) that will be used on the player character. A cosmetic can have multiple animationFiles.
    > Here are the different category of animationFiles that cosmetic can use : torso, waist, hair_mid, hair_back, sleeve_left, sleeve_right, legs, back_gear, facial_hair, eyes, face_gear, head_gear, head_gear_back, (hair_front technically exist but is unused currently)
  - A ui icon. This is the sprite used in the inventory and journal to represent the cosmetic.
  - A ui outline. This is simply the ui icon but in white, with one more row of pixel all around.
  - A [lut](https://github.com/Garethp/Mods-of-Mistria-Installer/wiki/lut). This is the file that defines the possible color of your cosmetic in-game, aka the palettes.