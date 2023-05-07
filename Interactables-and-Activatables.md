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
  > The Standard Repair Interact Object
   * FixedObject: the object being set active when interacting with
### Destory Interact
  > The Standard Destroy Interact object
   * Destroy Delay: How long before the object is destroyed after interactions.
### Replenish Interact
  > The Standard Replenish Interact
   * Slider Prefab: the prefab slider for this object. Find it in Prefab_GameComoponets_ReplenishPrefab
   * Max Value: the max value for the slider
   * Fill Speed: the speed at which the slider fills
   * Gradient: the color of the slider
   * speed: the speed at which the slider follows the players
### Button Plate
  > A simple pressure plate can be used on the floor or wall.  
The pressure plate must have a RigidBody setup with gravity off. Constraints turned on for any axis the object isn't supposed to move in. Rotation completed frozen. Use drag with RigidBody to reduce how fast the object can go down when an object is on it.
   * Pressure Distance: how far from the start can the pressure plate go before activating
   * Return Speed: how fast does the pressure plate come up back?
### Door Lock
  > Basic door script
   * Key: does this door have its key? Set True if the door doesn't require a key.
   * Key name: the name of the key. if there is no key, leave this blank
### Door Key
  > the key script for any locked doors.
   * Door: the door with the door lock script that this key opens
### On Collision
  > The standard script for cooling activatables when a through collisions
   * Check Tag: if a specific object, put the tag that should be checked here.
   * trigger: is the collision a trigger
Activate;
   * Enter/Stay/Exit: the three types of collisions set true for each type you need to check.
   * On Enter/Stay/Exit: for the three types of collisions. Set true if you want it to activate when that collision is detected. otherwise set it to false if you want it to deactivate.
### ToggleOnOff
  > On interacting, toggle a specific object to turn off 
   * toggle Object: the game object being turned off
   * Toggle On: can the object be turned on
   * Toggle Off: can the object be turned off
   * Message: the message played once the player interacts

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



