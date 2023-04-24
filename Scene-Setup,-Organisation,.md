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
## World Object ##
  > All objects which are static or contain no functions/scripts are world objects,

  > This includes Walls, floors, and random environment objects that are aesthetic only.
  1. World Objects must be contained in a single group labeled WorldObjects.
  2. Breakdown the world object into smaller groups for sections/rooms
  > Within those section groups, breakdown the world objects into:
  3. Wall elements should be grouped into their group; for example, for each (4-sided)room, you should have four wall groups, one for each side of the room.
  4. Floor can sit in section groups if there is only one, but if there are multiple floors, please create a floor group called "Floor"
  5. the Random environment object should be put in a Group called "AestheticObjects." 
  6. If heaps are in a group, please break them into smaller groups with appropriate names, following the Pascalcase convention for naming groups. For Example, "GarabagePile1".
  
