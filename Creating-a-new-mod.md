## Creating a new mod

Before you create a new mod, you need to evaluate what type of mod you're making, and choose the template to follow accordingly.

There are three types of g3man mods:

### Type C
This type of mod only patches existing game code, or modifies the game using other libraries.
Its folder structure is at minimum a single `mod.json` file.

Examples: [Nubby's Forgery Example Mod](https://github.com/Skirlez/nubbys-forgery-example-mod)

### Type B
This type of mod can patch existing code and define new data as well.
Its folder structure is a GameMaker project, plus a `g3man` subfolder containing the mod's definition in `g3man/base/mod`.

You define new objects/sprites/code by creating them in the GameMaker project. g3man can then merge them into the game you're modding, if you compile the mod's project and supply it with the datafile.

Examples: [Nubby's Forgery](https://github.com/Skirlez/nubbys-forgery), [Void Stranger Endless Void](https://github.com/skirlez/void-stranger-endless-void/)

In Endless Void's case, there's a special UndertaleModTool script used (`g3man/copy-game-assets.csx`) that copies specific Void Stranger sprites and audio into the mod's project directory. This is to enable you to run (some parts of) the mod from within the IDE, un-merged from the game, which has a lot of benefits (like being able to use the debugger, for example)

### Type A
Doesn't exist yet. In the future it may.


## Downloading the template

Choose from https://github.com/skirlez/g3man-templates
