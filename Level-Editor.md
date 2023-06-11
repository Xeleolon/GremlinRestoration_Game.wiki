## Goals
1. Be able to Snap a Prefabs object together for easy assembly of levels within scenes.

2.  Room Objects must snap to the floor of the other object floor on that face.

## Organisation for Editor
> All scripts/Prefabs/Material must be either named with "LevelEditor" or "LE" in front (to prevent issues with names and help identify components part of Level Editor)

## Issues with Creating Editor
* Unknown object Sizes vs. Scale
* Point of origin vs. object
* Different Snapping requirements between a room and a standard object

## Classes and requirements groups
World/Room
> Object which must link together only to create a room
Environmental objects
> Object which must snap to a surface inside a room and be organized to that new room pieces area