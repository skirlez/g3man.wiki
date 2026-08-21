In your mod.json, there is an "xdelta_patches" field, which allows you to apply Xdelta patches to game files when your mod is applied.

## `xdelta_patches`
A mapping between relative file paths and Xdelta patches. Example:

```json
"xdelta_patches": {
	"file_1.txt": "my_patch.xdelta",
	"folder_1/file_2.bin": "my_folder/my_other_patch.xdelta"
},
```
This will, on mod application, cause `my_patch.xdelta` from your mod folder to be applied to `file_1.txt` from the game folder.

And, `my_other_patch.xdelta` inside `my_folder` from your mod folder, to be applied `file_2.bin` inside `folder_1` from the game folder.

## Reading the modified file versions

g3man does *not* modify the original files when it applies these patches. Instead, it:

- Creates a folder for your mod in `g3man/live/(profile ID)/xdelta/(your mod's ID)`
- Copies the modified file to that folder, in the same relative position it was in the game folder.
  - So, for example, if you modified the file in the game folder `folder_1/file_2.bin`, you can find the modified file inside: <br> `g3man/live/(profile ID)/xdelta/(your mod's ID)/folder_1/file_2.bin`

So in order to make the game read from it, you must make a patch to change the path the game reads from.

You can get the appropriate live folder `g3man/live/(profile ID)` using the [g3man Game API](https://github.com/skirlez/g3man/wiki/g3man-built%E2%80%90in-APIs),
and by reading `g3man.live_path`.

So, in a patch for example, you'd want to change the path to something like:

`global.g3man_7.live_path + "/xdelta/(your mod's ID)/folder_1/file_2.bin"`

The reason why it's set up like this is:
- Patches handle conflict resolution when two mods apply the same file
- It is much easier to not keep track of every change being done to every file in the game's folder
