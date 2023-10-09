> Interactables and Activatables are the basic script components for all objects interacting with or activating.
# Interactables 
Interactables have 4 Classes;
   * Neutral (Variable = 0): if interaction with an object doesn't matter what interaction state the player uses, the interaction will occur. No Input Required. Replenish is now classed as a neutral interaction.
   * Repair (Variable = 1): Only when the player is in an interaction state of one can they interact with this object. Button Input; Keyboard (1)
   * Destroy (Variable = 2): Only when the player is in an interaction state of Two can they interact with this object. Button Input; Keyboard (2)
   * Spawn Bombs (Variable = 3): When the player is in interaction state of 3 will spawn a bomb
 


## Creating an Interactable ##
   * Create a new GameObject that will be the body and render the interactable
   * Find Your Interactable Scripts (Assets/Scripts/Interactables)
   * Add your Interactable Script to your new GameObject
   * Insure Your GameObject has A Collider and it is NOT A TRIGGER (exception only for the collision script)
   * Play with the setting of your new Interactables

## Interactable Base ##
   * **Radius:** _the scale of the Interactables interact range with which the player can interact._
   * **Off Set:** _the offset from the object's center, the interaction radius exists._
   * **Activatable:** _If Upon Interact, an activatable is supposed to activate and link the object with the activatable, which is supposed to be active._
   * **On Activate:** _Only usable for the core interactable script, used to set what state of activatable occurs upon interaction on the base interactable._
   * **Second Interaction:** _If interacted = true then instead of interacting with this script it will bypass it to interact with the game object assigned here instead. useful if you want a different event to occur at the finishing of the interaction._
   * **Task For Door:** _Assign a door object here if this script must be completed before the door open, warning if script isn't activate during start this will be missed so need to make sure the object awaking the script also has the door set as well._
   * **Partical Spawn Offset:** _the position from the origin of the game that particles spawn;_
   * **Debug Partical Position:** _if on shows the location of the particle spawn use with above offset to set the particle spawn._
   * **Partical Prefab:** _set the particle prefab that spawn on successful use here (Standard three interactable auto summon correct particle from the level manager)._
   * **Partical Dub Prefab:** _set the particle prefab that spawns if an unsuccess interaction occurs. (Standard three interactable auto summon correct particle from the level)_
   * **Animator:** _set the object with the animator that plays on interact here (useful if the object playing an animation is not the same as the interactable script)_
   * **Animation Start Open:** _set this as true if the object with animation has two start modes and you want it to be open/true._
   * **Activate Trigger Name:** _the animation trigger for start mode is useful if an object has two start animation modes if can have (Ensure Correct Spelling)_
   * **Correct Object:** _set the object that shell appears after interaction (not all interactable use this type)._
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



