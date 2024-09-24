### Images, Sounds, etc.

The images and sounds are my own. I created them from scratch. I recorded the sounds from the original game and cleaned them up. I used Paint, Krita, and Piskel.com to draw the various images, and Audacity to record, clean up, and edit the sounds. I am open to using free assets in the Retro skin for the characters and inventory items. But I have not found ones that I think fit the game well just yet. I will continue working on this and maybe draw my own if need be. I have pulled in a few free characters to test with and I have commented the code and added a readme.txt to include credits and URLs for these images.    

### Tiles, Grid, and Map

I created my own mapping system based on a map of the original game I found online and through trial and error to come up with a grid layout that worked to accurately recreate the original rooms. 

(https://www.reddit.com/r/gaming/comments/1tvmx1/complete_map_including_the_easte...) 

To come up with a layout for the rooms, I started numbering them left to right, top to bottom. Each row increase column increases 1 and each row jumps by 10. This limits this design to no more than 10 rooms per row and allows the code to easily calculate the next room to render based on the character travel off the screen in one of four directions. 

The room grids are found in an array in Map.js and Grid.js handles rendering the rooms. The rooms are laid out in a grid of 960 tiles (40 columns by 24 rows). This design is my own and I am sure there are much better Tile Engines available to do this. But for this competition I rolled my own custom version because using 3rd party tools was against the rules. I went through a number of interations with how this is done and finally settled on building an array with all of the rooms. It is fast and works well. 

The grids for each room are my own design based on the original game. I played around with different sizes to mimic the original game. I finally settled on 24 rows and 40 columns, as seemes to best mimic the layout and style of the original game. But I think I ended up going with tiles that are too large. I am using a 40x24=960 tiles @ 15x15 pixels per tile, which is fine for most things in the game, but is problematic for the walls when using the retro skin, as you cannot design a room with walls any smaller than 15x15 with the current approach of using each tile to define the canvas path. to resolve I can increase the size of the canvas, reduce the size of the tiles, and/or adjust the number of rows and columns. But I think using maybe 48 rows and 80 columns of 8x8 pixel tiles, and increasing the size of the canvas to make up the difference, might have been a better choice to get more detail and precision when working in the retro style. I realized this when trying to layout my Easter Egg demo screen where I needed more precision to align various playable elements. You will probably notice that the layout of the room, walls, and assets are not centered well. But at this point, it would be hard to go back and modify it. Maybe after the competition is over I will go back and make the changes. 


