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
   * Type: interaction type. No goal will be made if set to 0 and no goal is set.



