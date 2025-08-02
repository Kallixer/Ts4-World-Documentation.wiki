> **Tutorial Level:** Intermediate 

This tutorial will be focusing on adding new objects to .world files. The example in this tutorial will be using the SO_DesertPark_01.world which is a base game world (Desert Bloom Park).

Required tools:
- Sims 4 Studio
- TOOL mod by Twisted Mexi
- Optional: Better Build Buy by Twisted Mexi if you want easier access to debug objects

###  A) Basic Concepts

World files are made up of various elements that store information about objects. 
* World Data: 
     * ObjectManagerObjectData: Contains the data for objects that are further away from the active lots
          * Sims can't interact with these objects, they are just for decoration.
          * Footprint of objects is not viable, meaning Sims will walk through them.
* World Object Data: 
     * Lot########## (in this example for the SO_DesertPark_01 file its Lot89245504): Contains the data for objects that are closer to the active lots
          * Objects
               * Sims can interact with the objects from this category
               * Sims can't walk through these objects (if the footprint is properly set)
          * ObjectsNoScript
               * Sims can't interact with these objects, they are just for decoration.
               * Footprint of objects is not viable, meaning Sims will walk through them.


### B) Replace Existing Objects

This section focuses on replacing an existing object, like a picnic desk for a different picnic desk. The picnic desk is a functional object hence it will be placed in the World Object Data: Objects section.

Step 0: Open the Cheat Console
To open the cheat console in The Sims 4, press Ctrl + Shift + C (or Cmd + Shift + C on a Mac) while in the game. This will open a bar at the top of the screen where you can enter cheat codes. Don't type anything but make sure you see the following:
![CheatConsole](https://i.imgur.com/0aYoSfR.png)

Step 1: Locate the picnic desk, get the coordinates with TOOL mod

Now look for the picnic desk you want to replace, Shift+Click on the object to pull up the Debug Interactions and click on TOOL mod, then Move. A popup window will ask for coordinates. Leave it empty and click "OK". This will show the current position of the object. In this case we need to remember X: 406, Y: 307.

Visualized steps:

![Step1](https://i.imgur.com/uQj1Lgf.png)

Step 2: Find the object we want to have

Open up Sims 4 Studio, then click on Tools>>Browse Game Content>>Objects. This will open a tab with all game objects, type in picnic and choose a picnic table you like. Then click on the object's warehouse tab and choose the Object Definition of the color (swatch) you like and save the Instance number for later use (to notes for example). Then scroll up and save the Instance of the Footprint too.

![Step2](https://i.imgur.com/ovZlZhM.png)

Step 3: Locate the object in the world file

Open up the SO_DesertPark_01.world file and look for World Object Data. Since the object we are replacing is functional, it can only be stored in the Objects tab.

### C) Adding Simple Objects (Like trees, lamps etc.)


### D) Adding Grouped Objects (like a computer on a desk; desk and its chairs etc.)