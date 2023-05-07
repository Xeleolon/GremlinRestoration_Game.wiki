# Interactables #
## 4 Class of Interactable

### Neutral (Variable = 0) ### 
if interaction with an object doesn't matter what interaction state the player uses, the interaction will occur.
   > No Input Required
### Repair (Variable = 1) ###
Only when the player is in an interaction state of one can they interact with this object.
   > Button Input; Keyboard (1)
### Destroy (Variable = 2) ### 
Only when the player is in an interaction state of Two can they interact with this object.
   > Button Input; Keyboard (2)
### Restock (Variable = 3) ### 
Only when the player is in an interaction state of Three can they interact with this object.
   > Button Input; Keyboard (3)

## Creating an Interactable ##
   * Create a new GameObject that will be the body and render of the interactable
   * Find Your Interactable Scripts (Assets/Scripts/Interactables)
   * Add your Interactable Script to your new GameObject
   * Insure Your GameObject has A Collider and it is NOT A TRIGGER
   * Play with the setting of your new Interactables
### Radius ###
Radius is the scale of the Interactables interact range which the player can interact with by Keypress
### Trap Object ###
If Upon Interact, an activatable is supposed to activate and link the object with the activatable, which is supposed to active
