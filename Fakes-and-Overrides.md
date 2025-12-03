# Fakes

In a g3man GameMaker project, sometimes you may want to make an object inherit from an object in the vanilla game. To do this, you can declare a fake object by just making a blank object with the same name.

These are known as fake resources, and they (should) work for resource type.

Example:

Say we're making a mod for Nubby's Number Factory, and we want to make an object inherit from `obj_Interactable`.

In that game's UI system, the game checks for collisions with `obj_Interactable` under the mouse, and due to GameMaker's inheritence system, will also check for any objects that are children of `obj_Interactable`. So, all buttons inherit `obj_Interactable`, and that's how the game knows what you're pressing.

If we want to make a new button object and have it inherit from `obj_Interactable`, we'll declare and inherit from a fake object like so:

<img src="https://github.com/user-attachments/assets/23082d45-9461-4496-99c9-91d7e8db0daf" />


The result:

<img src="https://github.com/user-attachments/assets/1fb64cc6-d091-4e3e-a6ec-98e927439cb9" />



Well, this picture isn't very convincing. BUT that is in fact the "real" obj_Interactable, and the fake one we declared is nowhere to be found.



# Overrides

You can also override resources entirely.

An override resource is declared by naming it `g3man_override_x`, where `x` is the resource you're overriding.


`obj_Interactable` does not have any events by default in Nubby's Number Factory. Let's override it with our own version which has an Alarm 4 event.

So:

<img src="https://github.com/user-attachments/assets/e9b579e2-597a-449f-b959-2fa5ce2501c0" />

Gives:

<img alt="image" src="https://github.com/user-attachments/assets/73cef943-3853-4c8c-8001-2ce79460e3af" />

You can even still see that the code entry still has the override prefix in its name.


You may notice the override object still exists. Not only that, it in turn takes all the properties of the original object. This could change in the future and it'll be removed, but I'm not sure.




