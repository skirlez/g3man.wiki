# Adding new things

In order to add new objects/sprites/audio/code into the game, simply make them in your mod's GameMaker project.

Frida will build your project for you and place the output datafile (the file containing the compiled code/objects/sprites/audio from your project) as `out/MOD_ID/mod_data.win`. 

So, if you set `mod.json`'s `datafile_path` variable to `"mod_data.win"` (set by default in the template),
g3man will find that datafile, and take each of those code/object/sprite/audio entries and directly append them into the game.


For example:

In this project I have added an object, a room, and a sprite:

<img alt="image" src="https://github.com/user-attachments/assets/949c378e-3549-4935-8d30-9c0ccfe53c3a" />


When applying the mod, frida:
- Builds this project
- Places the output in out/MOD_ID/mod_data.win
- Calls g3man

g3man then:
- Reads mod.json's `datafile_path`, reads `mod_data.win`
- Takes every asset from that datafile and places it in the game

The result:

<img alt="image" src="https://github.com/user-attachments/assets/51136ac9-7bd9-41e6-80c3-799595a36ff3" />

# Watch out!
You might not have known this, but all GameMaker asset references in code compile down to indices.

For example, `a = obj_my_cool_object` will compile down to `a = index`, where index is just a number (the asset index of `obj_my_cool_object`).

The problem is that g3man appends all of your assets AFTER the vanilla assets. So, all of their indices will be offset.

If `obj_my_cool_object` had an index of 1, then when you run code like: <br>
```gml
instance_create_depth(x, y, 0, obj_my_cool_object)
```
it compiles down to: <br>
```gml
instance_create_depth(x, y, 0, 1)
```

So if you run this code inside the modded game, it will use the object with index 1 ***from the original game***, thus creating the wrong object. If the original game had 100 objects, `obj_my_cool_object` would be index 101 in the final merged datafile. And that's only if your mod is the only one adding new objects! You cannot predict what the index will be ahead of time.

## What to do about it
- Whenever you're writing code ***in your GameMaker project***:

  Obtain asset indices at runtime with `asset_get_index`.

  ```gml
  instance_create_depth(x, y, 0, asset_get_index("obj_my_cool_object"))
  ```
  This will work anywhere, as the index is obtained dynamically when that line is executed.
  I recommend setting up a macro like:
  ```gml
  #macro agi asset_get_index
  ```
  to save your fingers.  

  <br>
  Of note: Function calls are not compiled down to indices, so you can call your own project's functions as you wish.

  However, if you simply try to invoke a function
  from the base game while it isn't present in your project, the compiler will interpret that as you trying
  to invoke a function stored in the variable with that name. Which will likely then crash your game since the variable
  isn't defined.

  So, for vanilla functions, you should still use `asset_get_index` before calling.

  If there's a function in the vanilla game with the signature `base_game_func(arg1, arg2)`, it should be called like so:
  ```gml
  asset_get_index("base_game_func")(arg1, arg2)
  ```

- Whenever you're writing code ***inside gmlp patches***:

  You can use asset names directly.
  
  This is because patches run after the datafiles get merged, so the compiler
  will resolve the asset name correctly.
