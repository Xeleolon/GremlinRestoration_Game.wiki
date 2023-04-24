# Scene Setup #
## When setting up a new Scene, ##
### Scene Type ###
  > Select the Standard (URP) template, 
### Remove Unnecessary ###
  > Delete the Main Camera
### Import Essentials ###
  > Ensure all Components inside the Essential Folder, under Prefabs, are added to your scene Hierarchy.
### If You Don't Follow ###
  > (Missing Components can lead to errors about missing references and scripts the game is looking for.)

# Scene Organisation #
## Naming Convention ##
  > All objects in the scene should follow the Pascalcase naming convention. For example, "Wall1" or "KeyChamber"
## World Object ##
  > All objects which are static or contain no functions/scripts are world objects,

  > This includes Walls, floors, and random environment objects that are aesthetic only. Additional Lighting goes into this group.
  1. World Objects must be in a group labeled "WorldObjects."
  2. Breakdown the world object into smaller groups for sections/rooms
  > Within those section groups, breakdown the world objects into:
  3. Wall elements should be grouped into their group; for example, for each (4-sided)room, you should have four wall groups, one for each side of the room.
  4. Floor can sit in section groups if there is only one, but if there are multiple floors, please create a floor group called "Floor"
  5. the Random environment object should be put in a Group called "AestheticObjects." 
  6. If heaps are in a group, please break them into smaller groups with appropriate names, following the Pascalcase convention for naming groups. For Example, "GarabagePile1".
  7. Lighting should be grouped in a file named "Lighting."

## Interactables and Event object ##
  > Any object with a script or function
  
  > This is for anything supposed to do something in the scene. Excludes LevelManager, Player, Global Volume, and main Lighting for the scene.
  1. Event Object must be in a group labeled "EventObjects."
  2. BreakDown object into appropriate areas
  
