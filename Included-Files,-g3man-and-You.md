## Included Files
g3man fully supports mods having their own included files. It doesn't to do much to support them other than have Frida copy them when building.

You just need to remember that when your game is merged, your assets **won't be in the same folder as the datafile**.

They will instead be in `g3man/(currently applied profile)/(your mod ID)`.

g3man creates a Symlink/Junction called `g3man_applied_profile` that leads directly to the applied profile, so all you really have to do
is read from `g3man_applied_profile/(your mod ID)`.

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