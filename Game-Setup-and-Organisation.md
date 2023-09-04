# Scene Setup #
## When setting up a new Scene, ##
1. Scene Type 
  > Select the Standard (URP) template, 
2. Remove Unnecessary 
  > Delete the Main Camera
3. Import Essentials
  > Ensure all Components inside the Essential Folder, under Prefabs, are added to your scene Hierarchy.
4. If You Don't Follow
  > (Missing Components can lead to errors about missing references and scripts the game is looking for.)

## Importing materials and GameObjects into Scene ##
1. before importing, please check where the origin of your object for imports. 
   > (For most objects, this should be centered and placed at the bottom of the object)
2. if the objects require scripts or functions, please provide a readme file for how you intend it to work. In partial, where does the player interact with, and what interacts with the player? Or what function is required?
3. please name correctly, clearly, uniquely, and to naming conventions.

## Naming Conventions ##
* Prefabs, GameObjects, Scripts, Scenes, Folders, and Empty GameObject should be named with PascalCase. For Example, "WorldObject."
* Materials, Textures, and Animation should be named with camelCase. For example, "rockMaterial."
### Scripting ###
* Classes use PascalCase e.g. "GeneralClass"
* Methods use PascalCase e.g. "StandardMethod"
* variable use camelCase e.g. "standardInt" 

# Scene Organisation #
## World Object ##
  > All objects are world objects


  1. World Objects must be in a group labeled "World."
  > Group can be created using empty object/empty parents.

  2. each small area, room, level, path should be made into it own group and everything part of that group assigned to it, object like door which belong to two groups should be put into the group that makes the most sense for that door.

3. break the big groups up into small groups of floor, walls, decoration, tasks, ect. this is to help organise the files please use the first four file names listed first before adding extra groups names. 

4. the tasks group take any data with tasks designed to be completed in that area.

  
 ## Filing objects ##
> Please keep objects in their specific folder location for new items, scripts belong in their script folder, prefabs inside the prefab, etc
* if an object has a specific animation or material for its prefab, all those components should be placed inside a folder with the name of the prefab to help sort and locate that components element when assigning objects.
* if not specific but general use for most object place in standard folders for those componets
