## Included Files
g3man fully supports mods having their own included files. It does so by doing nothing.

Frida, when packaging, just copies them based on a path set in the project config (`gamemaker_included_files_export_path`).

So, to access those files in-game, you need to know where your mod folder is. Generally, g3man places your mod folder at
(game folder)/g3man/(applied profile ID)/(your mod's ID).

g3man creates a Symlink/Junction called `g3man_applied_profile` that leads directly to the applied profile, so all you really have to do
is read from `g3man_applied_profile/(your mod ID)`.

You can also utilize the [g3man Game API](https://github.com/skirlez/g3man/wiki/g3man-Game-API) to know what the currently applied profile ID is.

If your mod can be run either standalone or merged, [you can add a check for whether or not you are running in a merged or standalone context](https://github.com/skirlez/g3man/wiki/Checking-if-the-mod-is-merged-at-runtime), and do something like:

```gml
if (global.is_merged) {
    global.g3man_prepend = "g3man_applied_profile/mod_id"
}
else
    global.g3man_prepend = ""
```
and prepend `global.g3man_prepend` whenever necessary.

## Streamed Music
g3man automatically sorts the paths for streamed music for you, so you don't have to worry about it.

## Modifying Base Game's Included Files
g3man contains no functionality for modifying base-game included files, and this is by design. If you need to change a file the game loads at runtime, you should write a patch that changes the path the game loads to point to one of the included files from your mod (See the first section on this page).