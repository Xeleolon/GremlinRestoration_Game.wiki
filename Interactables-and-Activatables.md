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
   * **FixedObject:** _the object being set active when interacting with_
   * **Remove Model:** _Set true if the model with the interactable is removed on interaction_
   * **Destroy Mode:** _set true if on being removed instead of being deactivated the model is destroyed, this will also determine if the fixed object is being set to activate or being spawned in as well._
   * **Spawn Offset:** _If destroy mode is on then the fixed object will spawn into the object position with this offset_
   * **Spawn Rotation:** _if Destroy mode is on then the fixed object will spawn with a rotation matching this set rotation unless Use parent rotation is set true;
   * **Is Parent Rotation:** _ if Destroy mode is on then this bool is set if the object uses spawn rotation and spawn generally in the hierarchy or if the object spawn under the parent of the interactable.
   * **Required Item:** _place the item required for the repair to occur_
   * **Hold Interact for:** _how long you have to hold the interact button to get the repair to occur._
   * **Failed Message:** _What is the placement for the failed interaction message given to the player leave 0 if no message_
   * **Token Offset:** _token spawn offset from interactable position._
   * **Debug Token Position:** _set true to see the debug drawing for the spawn location(green) and destiantion(blue) for the token._
   * **Token Destination:** _Destination offset of token from the interactable position.


### Destory Interact
  > The Standard Destroy Interact object
   * **Destroy Delay:** _How long before the object is destroyed after interactions._
   * **Item Pickup:** _the item collected on successful destruction_
   * **No Destroy:** _set true if the object is to be only deactivated rather than destroyed from the scene._
   * **Broken Varaint:** _the gameObject that is set active on successful completion of destruction._
   * **Use Parent:** _set true if the object being destroyed is the parent_


### Replenish Interact
  > The Standard Replenish Interact
   * **Required Item:** _The item that needs replenishing (must be filled in)_
   * **Monster Request:** _Set true if this a monster request replenish, leave false if just standard replenish with the inventory._
   * **Failed Message:** _Place the ticket number for message displayed on failed, leave 0 if no message.
   * **Refill Object:** _place the object set active on successful refill_
   * **Hide Object:** _place the object that is hidden on successful refill_
   * **Animation Name:** _animation name played on successful refill_

### Button Plate
  > A simple pressure plate can be used on the floor or wall.  
The pressure plate must have a RigidBody setup with gravity off. Constraints turned on for any axis the object isn't supposed to move in. Rotation completed frozen. Use drag with RigidBody to reduce how fast the object can go down when an object is on it.
   * **Pressure Distance:** _how far from the start can the pressure plate go before activating_
   * **Return Speed:** _how fast does the pressure plate come up back?_
   * **Disable Jump:** _set true if pressure plate should force on ground = false_

### Door Controller
  > The Script in charge of doors, from open to closing, locks, and waiting for tasks the door controller controls.
The door controller will need animation for closing, opening, closed and open to work properly
   * **Door Open:** _is the door open on start_
   * **Activate On Interact:** _Does the door respond to the interaction of the player or does it have another function wich or lever which can open the door?_
   * **Require Key:** _Place the key item here for what type of key is required, place the master key to jam the door locked or leave null if no key is required.
   * **Messages:** (Task Not Completed, Unlocked, Locked) _ticket number for message being displayed for each instance leave 0 if no message to be displayed_
   * **Animation:** (Closing, Opening) _animation name for the colleration door transition states. make sure door has these otherwise the door won't open and close._

### PickUp
  > basic script focussed on simply picking up an object
   * **Item:** _The item being given by the pickup script_
   * **RePickUp:** _can you pick up more than one time_
   * **delay Next Pick Up:** _how long before you can next pickup, must have repickup selected._
   * **Animation Name:** _Name of the animation being played upon interaction_
   * **remove Object:** _object being hidden when no item can be picked up, leave empty if no object needs to be hidden_
   * **replace Object:** _what object is be shown when no item can be picked up, leave empty if no object to show._

### ToggleOnOff
  > On interacting, toggle a specific object to turn off 
   * **toggle Object:** _the game object being turned off_
   * **Toggle On:** _can the object be turned on_
   * **Toggle Off:** _can the object be turned off_
   * **Message:** _the message played once the player interacts_

## Non-Interactable, Interactions
### Non Interactables
  > to set an object as a non-interactable, give it a tag called non-interactable. this will till when an interaction occur on the object that it should be given a parent that contains an animation that play to cause the effect.
### On Collision
  > The standard script for cooling activatable when a through collisions
   * **Check Tag:** _if a specific object, put the tag that should be checked here._
   * **trigger:** _is the collision a trigger_
Activate;
   * **Enter/Stay/Exit:** _the three types of collisions set true for each type you need to check._
   * **On Enter/Stay/Exit:** _for the three types of collisions. Set true if you want it to activate when that collision is detected. otherwise set it to false if you want it to deactivate._
   * **Activatable:** _gameObject with the activatable script attached._
   * **Assign Itself:** _tick this if you want activatable to be the same game object that the script is attached to and it place the object into activatable.

# Activables
 > Activables are objects that require interactable to ask them to do something to be used, 
## Types
### Activable Activatable
 > Upon being Interacted, should the object toggle another object's active state
   * Turn On Off: the object that has its active state changed.
   * Turn off Self: should the gameObject turn itself off upon activating?
### Climbing Surface
  >Attached to a surface that is climbing need to add a Onclossion with a collider set up with trigger to work, the climbable area will be inside that collider.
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
### Water Fill
 > raise body of water on activating and lowers a body of water on deactivation
  * **WaterHeight:** _the value of how low or high the water can be changed set value as difference, x for down (no negative value) or y for up
  * **fill Speed:** _rate at which the water lowers or rises.
  * **Fill:** _is the body current set filled or unfilled._



