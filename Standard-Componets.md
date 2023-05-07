# Player
The Player Moves Relies on an empty game object for all movement with a Capsule Collider and a RigidBody. Its Rendering comes from the object within the empty game object.
## Player Movement
> The single script dedicated to the player contains Movement, Camera Controls, Interactions, Respawning, and Death.
### Interactions
> Zero for Neutral, One for Repair, Two for Destroy, Three for Replenish
* State: the current intention state the player is using. If a particular state the player should start with, set the state to that number.
* Refresh: the speed at which the next interaction can be done after the last.'
* Fire Ray: can the player do interactions
* Scroll Wheel Speed: The Speed the scroll takes to change from input to the new state.
> Wands: Assign the wands for swapping between when a change of state and playing of wands animation.
* Wand: the Wand game object
* Animation: the animation's name that plays when the wand interacts; ensure correct spelling.
### Respawn/Death
* Respawn Length: How long before the player respawns after death.
* Interact Active: can the player currently interact?
* Corpse: the prefab for the corpse left behind when the player died.
### Player Movement
* Speed: How fast the player can move
* Acceleration: How fast the player will get to max speed/max sprint speed.
* Sprint Speed: The additional speed gained when the player sprints
* Stop Speed: How fast the player stops.
* Jump: The maximum height of the player Jump.
* Fall Multiplier:  The multiplier of how fast you fall to the ground.
* Low Jump Multiplier: The multiplier of how fast you fall to the ground if you haven't jumped max jump.
* On Ground: a simple checkbox for if the player is currently on the ground
### Camera Movement
* Camera Acceleration: The rotation acceleration, in degrees / second
* Camera Sensitivity: A multiplier to the input. Describes the maximum speed in degrees / second.
* Camera Max Vertical Angle: The Maximum angle from the horizon the player can rotate in degrees
* Camera Input Lag Period: the period to Wait until resetting the input value. Set this as low as possible without encountering stuttering from the camera


# LevelManager
> Managers the Active Level. Contains Level Manager, Player Chat, and Goal Tracker Scripts
## Level Manager
### Menu Systems
* Next Level: name of the next level or scene (ensure correct spelling)
* Menu Name: name of the menu scene (ensure correct spelling)
* Menu Canvas: the canvas object for menu UI elements
* Victory Canvas: the canvas object for victory UI elements
* Death Canvas: the death object for death UI elements
* Current Level: the current level number
### Player UI System
* Change Scene: tick for forcing the change of current displayed icons outside of the play
* Test On Colors: used outside of playing, it changes the current display of icons' state
> Zero for off, one for repair only on, two for destroy only on, three for replenish only on, and four for all on.
* On Scale: the scale of the icon when the interaction is active.
* Off Scale: the scale of the icon when the interaction is not active.
* Icon: The image for the icon
* On Color: The color displayed when the interaction is active.
* Off Color: the color displayed when the interaction is not active.

## Player Chat
> The active message system gives messages to play.
* Canvas: game object for chat UI.
* Chat Text: text object for chat text.
* Max Time: maximum time for how long a message lasts.

## Goal Tracker
> The track progress of the object repair state.
* Check List: Checklist Canvas Object.
* Label Num Prefab: Label Prefab for checklist with Numbers.
* Label Check Prefab: Label Prefab for the checklist with a checkbox.
* Title Position: position of the title text on the checklist.
* Num of Labels: number of goals able to be shown in the checklist.
* Labels Offet: offset between each label.
### Standard Goals
* Name: just the name of the standard goal.
* Description: name showed in the checklist.
* Max Goals: max number of goals.

# Menu Manager
* Level: all the names of the level that can be played. (ensure correct spelling)
* Test Scene: name of the test scene. (ensure correct spelling)
* Test Scene Lock: a check if the test is locked from being accessed by the player.
* Level Text: Text object for the current level name.
* Code Text: a text object for cheat code text. (not working at the moment)


# Check Points
> Uses the prefab already built inside the prefab folder for checkpoints. Relies on the player passing through, destroy itself once used, and updates the player's respawn position.
* Update Players Size: Simple check to update the player size for the player object.





