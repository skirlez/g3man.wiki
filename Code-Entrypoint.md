# Code Entrypoint

As g3man is a general mod patcher, for any GameMaker game, it cannot provide an entrypoint for mods.

This means you have to create a patch if you want to make some code run on start up (or run at any point, in fact, unless you're using [overrides](https://github.com/skirlez/g3man/wiki/Fakes-and-Overrides)...)

So, this page will serve as a short guide on how to do that. We'll be using Nubby's Number Factory as an example.

To read more about the patching language which is shown in this page, view the gmlp section in the wiki's sidebar.


The first thing you should do is locate the **first room in the room order**, and check the objects that are created in it.
In Nubby's case, there's several to choose from:

<img src="https://github.com/user-attachments/assets/c8ef7a35-e8f6-4f54-9e08-1512bde423ca" />

Let's choose `obj_Debug`. Go into the object definition, and see if it has a Create event.

<img src="https://github.com/user-attachments/assets/af9ce4c2-98e2-4c2a-a269-43f6f431066a" />

In this case, it does. If the object you chose doesn't, try looking into the other ones. 
If none of them have a Create event, try checking if the room has a Creation Code entry, or maybe one of the objects has a Room Start event. Just try to find some code that runs early, and get its entry name.

Now onto writing the patch. It should look something like:
```php
meta:
targets = 'gml_Object_obj_Debug_Create_0'

patch:
write('
my_function()
')
```
This patch just adds a call to `my_function` at the start of the file.

You can just make `my_function` in the mod's GameMaker project:
<img alt="image" src="https://github.com/user-attachments/assets/19d18dd9-7e26-4c6a-a015-779cf98140bc" />


And you're done! Your code now runs on startup.

If you're not sure how to actually add the patch to your mod, see [this page](https://github.com/skirlez/g3man/wiki/Writing-and-adding-gmlp-patches-to-your-mod).
