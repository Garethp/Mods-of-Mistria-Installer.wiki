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

- Some cosmetics share the same lut (mostly the one using the basic color scheme).


## Extensive knowledge