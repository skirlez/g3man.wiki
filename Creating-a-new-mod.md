# Creating a new mod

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

<br><br>

If you're unsure, I would recommend just making a Type B mod, as there's not any downside other than your project having an empty GameMaker project if you decide not to add anything to it.

# Downloading the template

Choose either [Type C](https://github.com/skirlez/g3man-templates/tree/type-c) or [Type B](https://github.com/skirlez/g3man-templates/tree/type-b) from the g3man templates repository.

Then, you may download the source code (circled red), or use the GitHub template directly (circled light-blue).


<img width=90% alt="image" src="https://github.com/user-attachments/assets/c6bbc794-7a05-46b4-9712-6c5770b1031b" />

# Type B Exclusive Adventure: GameMaker Version
(Skip this section if you are making a Type C mod)

To make a Type B mod, you have to know *roughly* what GameMaker version the game is. <br>
In my experience, I haven't really had a bad version choice not work, but it could cause issues with discrepancies in features, for example. So try your best.


UndertaleModTool is *fairly* accurate at displaying the version in the titlebar:

<img alt="image" src="https://github.com/user-attachments/assets/0fc46aa5-8f86-4a54-9992-f8cbe47fbdd1" />

Once you have the version, head over to https://releases.gamemaker.io (or https://gms.yoyogames.com/ReleaseNotes.html if it's not recent)
and download the corresponding IDE version.

***Once in the IDE, make note of the runtime version you download.***

(It'll be needed later on)

### Upgrading the default GameMaker Project

The Type B template comes with a GameMaker project with IDE version 2023.4.0.84.
In modern versions of GameMaker, you can open ProjectTool from Tools -> Project Tool, and convert the project like so:

<img alt="image" src="https://github.com/user-attachments/assets/5ee79997-5b82-4571-a0aa-b463405948ec" />


You're on your own for converting it on versions that don't have ProjectTool. It asks you to give it a new folder, and it's kind of annoying. You can figure it out.

It may be easier to just recreate the project entirely. Delete `g3man-mod.yyp`, `g3man-mod.resource_order`, `rooms`, `options`.
Create a new GameMaker project in that directory (name does not matter). Rename the default room to `g3man_must_exist` so g3man knows to filter it. (A room is required to exist for the project to build)

# Build Scripts

The templates come with Python scripts to build (in the case of Type B), package, and run (test) the mod.
The first thing you should do is configure these.

For Type C, these are in the repository's root (initial) directory.
For Type B, these are in the `g3man` folder.

1. Copy `.user-config-template.ini` and rename it to `user-config.ini`.
   (Alternatively, trying to run any of the scripts will do this for you)
2. Open the file up for editing, and fill in the variables.
