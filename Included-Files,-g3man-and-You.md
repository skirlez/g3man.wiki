## Included Files
g3man fully supports mods having their own included files. It does so by doing nothing.

Frida, when packaging, just copies them based on a path set in the project config (`build.options.included_files_export_path`).

So, to access those files in-game, you need to know where your mod folder is. Generally, g3man places your mod folder at
`(game folder)/g3man/(applied profile ID)/(your mod's ID).`

Since you cannot know what the user's profile ID will be ahead of time, you must use the [g3man Game API](https://github.com/skirlez/g3man/wiki/g3man-Game-API) to know where the folder is located. Specifically, you can use `g3man.profile_path` to get the folder where your mod's folder will be.

Example (getting the path to your own `mod.json` file)

```gml
// assuming you have a macro like:
#macro g3man global.g3man_7 

var path = $"{g3man.profile_path}/my_mod_id/mod.json"
```

If your mod can be run either standalone or merged, [you can add a check for whether or not you are running in a merged or standalone context](https://github.com/skirlez/g3man/wiki/Checking-if-the-mod-is-merged-at-runtime), and do something like:

```gml
// assuming you have a macro like:
#macro g3man global.g3man_7 

if (global.is_merged) {
    global.g3man_prepend = g3man.profile_path + "/" + (your mod ID here)
}
else
    global.g3man_prepend = ""
```
and prepend `global.g3man_prepend` whenever necessary.

## Streamed Music
g3man automatically sorts the paths for streamed music for you, so you don't have to worry about it.

## Modifying Base Game's Included Files
g3man contains no functionality for modifying base-game included files, and this is by design. If you need to change a file the game loads at runtime, you should write a patch that changes the path the game loads to point to one of the included files from your mod (See the first section on this page).
