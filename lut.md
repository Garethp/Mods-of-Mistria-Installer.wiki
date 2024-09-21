# lut in FoM

## Basic knowledge
- lut means "look up table"
- The game uses lut to color the pixels of various things in the game, like cosmetics, animals, some HUD parts,...
- lut can be of multiple dimensions, but most are 256 pixels tall, and at least 2 pixels wide

### Cosmetic lut
- luts for cosmetics define the different palettes/color scheme of said cosmetic.
- the width of the lut is defined by the number of palette that you want. If you want 3 palettes, then the lut will be 3+1=4 pixels wide.
- To explain the columns :
  - The first column of 256 pixels should match the colors of the sprite you draw
  - The second column (and others after that) will define the different palette/color scheme of the cosmetic in-game
![image](https://github.com/user-attachments/assets/cc85d783-10c7-4900-99b7-bc45ad5e29f1)
- Now that we are done with the width, let's talk about the height : 
  - Rows on the lut define the color a pixel from the base sprite can have in the different palette
  - Each different colors on the base sprite have one row assigned to them on the lut
![image](https://github.com/user-attachments/assets/df027753-8fd4-49e8-8ee3-a3a092ac4c2d)

- Some cosmetics share the same lut (mostly the one using the basic color scheme).


## Extensive knowledge