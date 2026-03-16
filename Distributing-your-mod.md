# Distributing your mod

## Through g3man

You can run `frida.py package --zip` to create a ZIP of the `out` folder automatically. The `--zip` flag will adhere to `frida-project-config.jsonc`'s `zip_exclude` field, which is a string array, and defaults to excluding just the `profile.json`.

After sending the ZIP to others, they can then import your mod from that ZIP using the g3man UI.

In some cases, you may want to package your mod as a profile. This is done with [Void Stranger Endless Void](https://github.com/skirlez/void-stranger-endless-void/tree/main/g3man), so it can utilize the fact profiles can set the save folder to be different (so, when that profile is applied, the save is fully separated from the player's vanilla save).
If you want similar behavior, define `zip_exclude` and set it to not include `profile.json`.

Additionally, you can make a `profile.json` file in the `base` folder; Frida will copy it to the `out` folder and not override it. This will allow you to tweak the other settings of the profile.

## Through an .xdelta
Nothing is stopping you from also distributing your mod as an .xdelta, as all g3man really does is modify the data.win. Just have a plan on how to deal with included files your mod needs, if it has any (like streamed music).