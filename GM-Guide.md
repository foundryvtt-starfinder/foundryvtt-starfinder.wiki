_Note that this page is a work in progress, and some information may be missing or not up-to-date with the current game system version._
# GMing Basics

The minimum to run a Starfinder game in Foundry is a scene to play on and actors to use. There are extra layers of fluff that can be added on top of that for visuals, sound and QoL improvements, but let’s start with the basics. There are many different ways to do this, but this is just an example.


## Scenes
A general Foundry guide to scenes can be found here: https://foundryvtt.com/article/scenes/


## Importing a map
Paizo maps are generally not very easy to import. The grid is uneven and they need to be stretched a different amount in each direction. A handy tool for doing that is the brilliant tool Map Align (which can be found here: https://www.fantasygrounds.com/forums/showthread.php?19813-Map-Align-Utility-to-scale-and-align-map-to-grid ). You’ll want the LAA aware version, so make sure you grab the right zip. There is also a good video guide in that post.

Step 1: Get the map from the PDF. I use Adobe Acrobat Reader for it, click the image, ctrl+c, open it up in Gimp, ctrl+shift+v (import), ctrl+shift+e (export), save it as jpg. The image is, unfortunately, unusable as a map because of how stretched it is. Note: There are other ways to get an image file from a PDF, and some that will get all the images in the file, but I personally find this method to be fine.

Step 2: Open the map image file in Map Align. Zoom in on the map in the top left corner, where you have a clear grid square. 

![image34](https://user-images.githubusercontent.com/2079751/169414907-f531e243-cfac-4a11-8378-6cb89687662a.png)

Click the _Draw new grid_ with the mouse button.

![image16](https://user-images.githubusercontent.com/2079751/169414989-4135cccf-8f48-4c61-9d93-3b1777d6b67a.png)

Draw the box as close as you can to the grid. The closer you get it, the easier it is to align in the next step.

![image6](https://user-images.githubusercontent.com/2079751/169414967-e6531d3e-feb3-4560-b657-85efcb470ca5.png)

Once that’s done, the red grid overlay should line up quite well with the map grid, but not quite right. Check the bottom right corner of the map. 

![image17](https://user-images.githubusercontent.com/2079751/169414990-e2eb32d3-f5af-4049-bd80-c818feed04ae.png)

As you can see, height is good, but width isn’t right. Increase and decrease the tile width by 1/8 until you get it as close as you can for a square close to the bottom right corner. If it’s still not quite right, click the 1/6 once and then try again with 1/8. 

![image29](https://user-images.githubusercontent.com/2079751/169414897-9c4d81bd-73c0-43d4-b5dd-0833cdad5b1c.png)

Because we started with the top left corner, and then aligned it with the bottom right corner, we shouldn’t have to do more adjustments. For some maps, there’s no grid square you can see in the corner - most commonly for starship maps - and you’ll have to use something closer to the middle. It gets more difficult and you’ll have to check the different areas of the map as you change the tile width or tile height. 

![image30](https://user-images.githubusercontent.com/2079751/169414898-3d96de1f-167c-4568-9fc7-7f8252bf4de8.png)

Save the map, and you now have a grid that is easily aligned in Foundry. 

Step 3: Upscaling. Map Align doesn’t do so well on image quality. A solution is to upscale the image. It’s entirely optional, but if it’s a map with lots of details I personally think it’s worth it. For this example, I used https://bigjpg.com/ (and lots of yelling ENHANCE! at my monitor). I haven’t done comparisons on the different available upscaling sources, but I think this one suits my purposes. It has a few different settings, is free, and lets you do more than one image. It’s difficult to show a fair comparison in this document, since the format used to show the comparison will make a difference. The differences are clearer than the example shown, but for the purposes of giving you an indication of what it might look like, it works.

![image32](https://user-images.githubusercontent.com/2079751/169414901-5a2b7419-d70d-42af-8105-90da96c76b61.png)

Original (size: 3.13MB): You can see Paizo’s terrible grid in action.

After Map Align (size: 515KB): Grid is good, but lots of detail is lost. It’s quite grainy. 

Upscaled art highest noise reduction (size: 2.2MB): Least grain. Changes the style slightly.

Upscaled photo medium noise reduction (size: 2.03 MB): Not as good as maximum noise reduction, but same size. 

Upscaled photo maximum noise reduction (size: 2.11 MB): Doesn’t change the style, looks closest to the original. 

Upscaled converted to webp (size: 900KB: The upscaled photo maximum noise, exported from Gimp as webp. The quality is as good as, or better, than the original, while still being fairly small. This is the end product I use.

Step 4: Load it into Foundry, as per Foundry’s own guide. The image file from Map Align will tell you the grid size. Default is 70, so if you set it to that when making the scene, it should be aligned right away. Occasionally, the upscaling will change the grid size. This example map I used gave me four Foundry grids per map grid. So I set the grid size in configuration to double the default size (140), and the grid was perfectly aligned. 

![image45](https://user-images.githubusercontent.com/2079751/169414919-d3941440-43a5-4c31-a6be-649f623be6fa.png)

You can use the module Grid Scale Menu to make aligning grids easier if they’re the right size, but not exactly aligned. 

![image20](https://user-images.githubusercontent.com/2079751/169414992-cb9c3557-ce9c-47ca-af04-cf0825a922f2.png)

When the module is active, click the wrench and then the ruler. Click as close to a corner of the map grid as you can, and then choose the other ruler and do the same thing. 

Step 5: Add walls and lighting. Lots of good guides on how to do that. I suggest Encounter Library. Walls: https://www.youtube.com/watch?v=rXytTcZrGNo. Lighting: https://www.youtube.com/watch?v=nvv0GJINMoE

The scene is done. All in all, it takes me about 5-10 minutes for the steps before adding walls and lighting, about half of which is waiting for upscaling. 


## Setting up NPCs
Three words: Starfinder Statblock Parser. It is, by far, the best module for the Starfinder system on Foundry. Most of the non-named NPCs in Starfinder are added to the Alien Archives compendium, but it’s not a catch-all by any means. 

Once the Starfinder Statblock Parser is running, under the Actors Directory you have a new button at the bottom. 

![image4](https://user-images.githubusercontent.com/2079751/169414965-1ec33d1d-48f8-49c6-af16-d754a475b23f.png)

Copy a statblock (from a PDF, aonsrd.com, or one made by the monster builder on sfrpgtools.com). Click the Parse Statblock button, and paste it into the dialog that pops out. Click Ok, and it’ll make the NPC for you. Yes, it really is as easy as that. 

Note: Some things will disrupt the parsing. If an item is specified as coming from a book with superscript, such as the AR in Warfanᴬᴿ, it won’t find the proper item. It’s not a big deal, but it’s easier to just remove the superscript from the statblock before you paste it, than it is to enrich the item object with information afterwards.

When you parse a statblock, the NPC will have a loot bag under its Inventory. 

![image25](https://user-images.githubusercontent.com/2079751/169414889-93b75539-a5df-422e-b032-8f289929af05.png)

If you want to let your players loot the enemy, all you have to do is drag that bag to the map scene/canvas. The players can then double-click it on the map and get a “loot sheet”, from which they can take the items by dragging it to their inventory.

It’s important to note that the NPC attack bonus and damage comes from the weapons. Looking at the Underwater Tactical Spear. 

![image64](https://user-images.githubusercontent.com/2079751/169414957-6857570f-a987-44a3-9469-85324d5d1fdf.png)

If you give a player the weapon that isn’t in the loot bag, or if you give a player a weapon from an NPC in Alien Archives that doesn’t have a loot bag, they will also get the bonus to attack rolls and the NPC’s damage bonus. You don’t want that.