# Fakes

In a g3man GameMaker project, sometimes you may want to make an object inherit from an object in the vanilla game. To do this, you can declare a fake object by just making a blank object with the same name.

Example:

Say we're making a mod for Nubby's Number Factory, and we want to make an object inherit from `obj_Interactable`.

In that game's UI system, the game checks for collisions with `obj_Interactable` under the mouse, and due to GameMaker's inheritence system, will also check for any objects that are children of `obj_Interactable`. So, all buttons inherit `obj_Interactable`, and that's how the game knows what you're pressing.

If we want to make a new button object and have it inherit from `obj_Interactable`, we'll declare and inherit from a fake object like so:

<img src="https://github.com/user-attachments/assets/23082d45-9461-4496-99c9-91d7e8db0daf" />


