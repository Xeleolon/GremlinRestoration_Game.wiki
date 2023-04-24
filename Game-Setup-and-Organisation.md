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
  > All objects which are static or contain no functions/scripts are world objects,

  > This includes Walls, floors, and random environment objects that are aesthetic only. Additional Lighting goes into this group.

  1. World Objects must be in a group labeled "World."
  > Group can be created using empty object/empty parents.

  2. Breakdown the world object into smaller groups for sections/rooms
  > Within those section groups, breakdown the world objects into:

  3. Wall elements should be grouped into their group; for example, for each (4-sided)room, you should have four wall groups, one for each side of the room.
  4. Floor can sit in section groups if there is only one, but if there are multiple floors, please create a floor group called "Floor"
  5. the Random environment object should be put in a Group called "Aesthetic." 
  6. If heaps are in a group, please break them into smaller groups with appropriate names, following the Pascalcase convention for naming groups. For Example, "Garabage1".
  7. Lighting should be grouped in a file named "Lights."

## Interactables and Event object ##
> Any object with a script or function
  
> This is for anything supposed to do something in the scene. Excludes LevelManager, Player, Global Volume, and main Lighting for the scene.
  1. Event Object must be in a group labeled "EventObjects."
> Group can be created using empty object/empty parents.
  2. create a separate file inside specific for essential level items that must be completed called "Essential"
  3. Break down objects into appropriate areas and smaller groups for rooms/sections and name them with PascalCase. 
  
 ## Filing objects ##
> Please keep objects in their specific folder location for new items, scripts belong in their script folder, prefabs inside the prefab, etc
* if an object has a specific animation or material for its prefab, all those components should be placed inside a folder with the name of the prefab to help sort and locate that components element when assigning objects.
* if not specific but general use for most object place in standard folders for those componets
