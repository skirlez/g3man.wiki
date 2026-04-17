# g3man Game API
g3man offers its own API objects. Mods can request that the g3man API be available by [importing](https://github.com/skirlez/g3man/wiki/Dependencies-and-API-Objects) it:

```json
"imports" : [
  "g3man_7"
]
```

This import is special in the sense that g3man itself will include the code to create the API objects only if any mod imports it. It's also why I recommend declaring it as seen above, with no contingency, because it cannot fail.

## API object fields

This section will contain documentation regarding the latest API object, `g3man_7`.


### `disabled_mods`

String array containing all mods disabled by the user. They are still in the profile folder, so still accessible to the game. Mods that interact with other mods can utilize this array to know which folders belong to disabled mods.

### `mod_order`

String array containing all (enabled) mods, in the order they were at the time of application.

### `profile_path`

The path, relative to the game folder, of where the applied profile folder is.
You can use this to get to your mod folder, as it will be in `(profile_path)/(your mod's ID)`.

### `live_path`

The path, relative to the game folder, of where the applied profile's "live" folder is.



