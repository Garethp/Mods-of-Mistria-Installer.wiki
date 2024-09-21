# lut in FoM

## Basic knowledge
- lut means "look up table"
- The game uses lut to color the pixels of various things in the game, like cosmetics, animals, some HUD parts,...
- lut can be of multiple dimensions, but most are 256 pixels tall, and at least 2 pixels wide

### Cosmetic lut
- luts for cosmetics define the different palettes/color scheme of said cosmetic.
- the width of the lut is defined by the number of palettes you want. If you want 3 palettes, then the lut will be 3+1=4 pixels wide.
- To explain the columns :
  - The first column of 256 pixels should match the colors of the sprite you draw
  - The second column (and others after that) will define the different palette/color scheme of the cosmetic in-game
![image](https://github.com/user-attachments/assets/cc85d783-10c7-4900-99b7-bc45ad5e29f1)
- Now that we are done with the width, let's talk about the height : 
  - Rows on the lut define the color a pixel from the base sprite can have in the different palette
  - Each different colors on the base sprite have one row assigned to them on the lut
![image](https://github.com/user-attachments/assets/df027753-8fd4-49e8-8ee3-a3a092ac4c2d)
  - If you try adding your own row to add color to a sprite, it will very probably show up as black in game, even if you colored the whole row and also edited the sprite. <ins>**That's because the row you should color out of the 256 possible is based on the value of the color you want to add**</ins> (this is a theory but it seems to work).
    > To explain again : The color you add on the sprite has a value (maybe something based on the RGB value, but not sure about that), and it's that value that defines which of the 256 rows of the lut it will read.
  - So to not have to use advanced technique to find which row to color for your mod, we recommend <ins>**to stick to an existing lut, and only use the colors on the first column to color your modded sprite**</ins>. It won't impact the cosmetic in-game, as the palettes in-game are defined by the other columns of the lut. You can color those columns however you want as long as you don't touch the first column.

- Some cosmetics share the same lut (mostly the one using the basic color scheme).


## Extensive knowledge