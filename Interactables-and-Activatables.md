> Interactables and Activatables are the basic script components for all objects interacting with or activating.
# Interactables 
Interactables have 4 Classes;
   * Neutral (Variable = 0): if interaction with an object doesn't matter what interaction state the player uses, the interaction will occur. No Input Required
   * Repair (Variable = 1): Only when the player is in an interaction state of one can they interact with this object. Button Input; Keyboard (1)
   * Destroy (Variable = 2): Only when the player is in an interaction state of Two can they interact with this object. Button Input; Keyboard (2)
   * Restock (Variable = 3): Only when the player is in an interaction state of Three can they interact with this object. Button Input; Keyboard (3)


## Creating an Interactable ##
   * Create a new GameObject that will be the body and render the interactable
   * Find Your Interactable Scripts (Assets/Scripts/Interactables)
   * Add your Interactable Script to your new GameObject
   * Insure Your GameObject has A Collider and it is NOT A TRIGGER (exception only for the collision script)
   * Play with the setting of your new Interactables

## Interactable Base ##
   * Radius: the scale of the Interactables interact range with which the player can interact.
   * Off Set: the offset from the object's center, the interaction radius exists.
   * Trap Object: If Upon Interact, an activatable is supposed to activate and link the object with the activatable, which is supposed to be active.
   * Interaction State: leave alone. A bypass from the interaction core to its scripts is built from it.
   * Interacted: check if the object has been interacted with.
   * Activate Animation: if, upon interacting, the object has an animation to play, put the name of the animation being played here. (Ensure Correct Spelling)
Achieve Goal
   * Goal: if a nonstandard goal, describe the goal here. Keep it short.
   * Ticket: public variable to check if the object received a ticket from the goal tracker. A negative number means it isn't using a goal.
   * Type: interaction type. No goal will be made if set to 0, and no goal is set.
## Types
### Repair Interact
### Destory Interact
### Replenish Interact
### Button Plate
### Door Key
### Door Lock
### On Collision
### ToggleOnOff

# Activables
> Activables are objects that require interactable to ask them to do something to be used, 
## Types
### Activable Activatable
> Upon being Interacted, should the object toggle another object's active state
* Turn On Off: the object that has its active state changed.
* Turn off Self: should the gameObject turn itself off upon activating?
### Damage Player
> When activated, kill the player.
* Death Wait: how long should it wait before trying to kill the player? If deactivated will stop trying to kill the player
* Kill Message: the message sent to player chat. Upon killing the player.
### Destory On Activate
> Destroy the gameObject it part of when activated
### Finish Level
> Upon being activated, calls the level manager to finish the level.
### Spike Trap
> shoots an object forward.
* Distance: how far will the object move forward?
* Speed: how fast will it move forward?
* Spike: Object being moved forward.



