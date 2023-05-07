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


