
> Originally written by LunarBritney

*This tutorial will cover how to unlock, adjust and edit existing apartment lots.*

Find the neccessary mod package in the code tab for this Repository. (LunarBritney_BreakApartments.package)

Notes:
- While the architectural elements are done on a world default basic, the objects are done per save.
- Foundations on apartment lots turn invisible. This is by design.
- As this tutorial does not cover adding/removing apartments, your edited lot must have the same amount of apartments.
- Every apartment must have at least one room on the first floor to show up in the map apartment picker and is not loaded.
- This tutorial does not apply to penthouses
- If you would like to reverse the changes to the world file, replace it with an unedited version or repair your game.
## Before you start
- ⚠️ Backup your saves, screenshots, tray and mods folder. ⚠️  (Standard practice)
- When you get to it, also backup the world file you are about to edit. (This allows to easily revert the changes)
- Remove all mods (to avoid confusion and other possible problems)
- Do not open older saves you might care about once the *LunarBritney_BreakApartments* package has been installed. It will break all apartment lots by design.
- Make sure you have either City Living (recommended) or Eco Lifestyle, For Rent and the newest version of Sims4Studio installed.

## Unlocking the apartment lot
1. Make a new mod-free save (to make sure it is not tainted by anything).
2. Save and close the game.
3. Place the *LunarBritney_BreakApartments* package into your *mods* folder and load into your newly created save.
4. Choose an apartment block/building and remove any possible households living in it (This save is strictly for the lot itself). Make sure to choose one with the desired amount of apartments.
5. Load into the chosen apartment and first change the lot type to Residental Rental, and then back to Residental. (This is crucial as the game will remove old lot data)

## Building process
1. Edit the lot in build and buy mode. Remember to follow the notes stated above. (Do not use your library, this has shown to not work in tests)
2. Once finished, change the lot type to Residental Rental and use the unit system to mark out your apartments.
3. Save and close the game.
4. Remove the  *LunarBritney_BreakApartments* package from your mods folder. It will not be needed after this step.

## Extracting the apartments
1. In your *saves* folder, locate your *.save* file and open it in Sims4Studio. (You can either sort the saves by date modied in File Explorer or find the .save file name in the main menu to find it)
2. Locate the Zone Object Data for the edited apartment lot by using the search/filter function and write the name of the lot in the save file.
3. There will be multiple Zone Object Data resources for the same lot (one for each apartment), select the one that is bigger than 9 bytes. Follow this carefully!
4. With the correct Zone Object Data selected, click the *Batch Export* button (Important that it is BATCH Export!). We need it exported as a file to later import it.

## Importing to the .world file
1. Locate your game files (not in *Documents*) and go into the correct EP folder/Worlds/Areas;
	- EP03 - City Living
	- EP09 - Eco Lifestyle
2. Copy and move the .world file corresponding to the district the edited apartment lot is located in. Use the [World List](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-List#ep03---city-living-worlds) to find the correct one. The world files cannot be edited while in the game file folders. (At this point it is also recommended to save an unedited version of the world file.)
3. Open the .world file, click *Batch Import* (BATCH Import!) and choose the exported Zone Object Data from before.
4. Locate the World Lot Architecture resource for the apartment lot, by searching for the Instance found below;

**Art District:**
-  D0C921677B1E65FE - Hakim House 
-  B0CC32615795A3BF - Medina Studios 

**Fashion District:**
- 8AB9C0A527190B97 - ZenView
- CC649FC60A8903A9 - Chic Street

**Spice Market:**
- E11B88B9019A2BD3 - Culpepper House 
- 5F2A86A8DA23EC0C - Jasmine Suites 

**Uptown District:**
- 8A5843A4BCF031CC - Landgraab
- 695EC3308A751FDB - Spire Apartments
- 65BE9623187A88CA - Alto Apartments

**Grims Quarry (Suburbs):**
- A763BA367F264CAC - Stonestreet Apartments 

**Conifer Station (Inner City):** 
- 0A208A24828C6EB5 – Pinecrest Apartments

6. Once the World Lot Architecture with the correct Instance has been located, select it and open up the *Records* list.
7. Select all resources (by holding ctrl) except X9118FDFF and Venue Info and delete them with the *Remove button* in that window. 
8. Locate the Zone Object Data you imported for the apartment lot (If you have only imported one, there is only one in the world file).
9. Select it and open the *Records* list.
10. Put both the *Records* windows side by side so you see both on your screen at the same time.
11. Select all resources in the Zone Object Data's *Records* list, except X9118FDFF and Venue Info.
12. Simply drag all selected resource to the other *Records* list belonging to World Lot Architecture.
- KEEP THE WINDOWS OPEN!
## Editing X9118FDFF

1. Now select X9118FDFF in both windows and open the *Items* list.
2. In the Zone Object Data window, delete the first item in the *Items* list. (This is the plex of the shared space also knows as Common Area in tuning)
3. In the other *Items* list, belonging to World Lot Architecture, look through the items and find the one whose *BlockID* sticks out which will be the shared space plex. Usually units will be have the *BlockID: 1,2,3* etc, while the common area will have *BlockID: 100*, or the opposite! (*100, 101, 102* and then *1*). In the Jasmine Suites for example, the odd one has *BlockID: 100*, while the Spire Apartments are the opposite.
4. Delete the *shared space* item, which has an odd *BlockID*.
5. Now select the first item in both *Items list* (where we are) and click on *Edit Items* under *WallBlocks* and place the windows side by side.
6. Select and delete all *items* in *WallBlocks* in the World Lot Architecture one.
7. Select all *items* in *WallBlocks* for the Zone Object Data and drag them over to the World Lot Architecture. Step 6 & 7 will remove and replace the old *items* with your new custom ones.
8. Repeat Step 6 & 7 for all *plexes/items* in the *Items list*
9. Click save and close all windows, including the .world file itself. You should now have saved everything and closed down Sims4Studio.

## Replacing the world file
- Now copy/move your edited world file into the *Areas* folder you first found it. If/when prompted, choose to replace the file.
- Open the game, create a new save and load into a unit of the changed apartment lot. (Don't be scared of the mess of objects, we have not gotten to that yet.) If there are random objects.
- Save and close the game.

## Replacing the objects
1.  Locate the save file created in the last chapter in your *saves folder*
2. Batch import the Zone Object Data that holds the custom apartment that we have worked with before.
3. Also locate the save file's Zone Object Data
4. Open the *objects* list in both resources, then *objects* again in that window so you end up with a list of object entries.
5. Remove any entries in the save file's list, then select and drag over all object entries from the custom Zone Object Data.
6. Save everything and close Sims4Studio.
7. You should now see all of the objects on the lot (Only in the specific save file you edited though)

At this point you have a fully custom apartment lot if everything went well.
Enjoy!
