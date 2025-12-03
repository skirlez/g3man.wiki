# Adding New Things

As was said earlier, in order to add new objects/sprites/audio/code into the game, simply make them in the mod's GameMaker project.

Frida will build your project for you and place the output datafile (the file containing the compiled code/objects/sprites/audio from your project) as `out/MOD_NAME/mod_data.win`. 

So, if you set `mod.json`'s `datafile_path` variable to `"mod_data.win"` (set by default in the template),
g3man will find that datafile, and take each of those code/object/sprite/audio entries and directly append them into the game.


For example:

In this project I have added an object, a room, and a sprite:

<img alt="image" src="https://github.com/user-attachments/assets/949c378e-3549-4935-8d30-9c0ccfe53c3a" />


When applying the mod, frida:
- Builds this project
- Places the output in out/MOD_NAME/mod_data.win
- Calls g3man

g3man then:
- Reads mod.json's `datafile_path`, reads `mod_data.win`
- Takes every resource from that datafile and places it in the game

The result:

<img alt="image" src="https://github.com/user-attachments/assets/51136ac9-7bd9-41e6-80c3-799595a36ff3" />
