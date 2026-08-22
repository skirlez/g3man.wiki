
# Built-in API objects
g3man offers its own API objects. Mods can request that any of these APIs be available by [importing](https://github.com/skirlez/g3man/wiki/Dependencies-and-API-Objects) them:

```json
"imports" : [
  "g3man_7",
  "assets_1b",
  "vanilla_assets_1b"
]
```

These imports are special in the sense that g3man itself will include the code to create the API objects only if any mod imports them. It's also why I recommend declaring them as seen above, with no contingency, because it cannot fail.

## g3man Game API

This section will contain documentation regarding the `g3man_7` API object.

### `disabled_mods`

String array containing all mods disabled by the user. They are still in the profile folder, so still accessible to the game. Mods that interact with other mods can utilize this array to know which folders belong to disabled mods.

### `mod_order`

String array containing all (enabled) mods, in the order they were at the time of application.

### `profile_path`

The path, relative to the game folder, of where the applied profile folder is.
You can use this to get to your mod folder, as it will be in `(profile_path)/(your mod's ID)`.

### `live_path`

The path, relative to the game folder, of where the applied profile's "live" folder is.

## Asset APIs
There are two asset-related API objects, `assets_1b` and `vanilla_assets_1b`.

### Vanilla Assets API
`vanilla_assets_1b` is simple: Its members are simply the game's vanilla assets.

Assuming `spr_a` and `obj_b` are assets in the vanilla game, you can run code like the following:
```js
#macro vanilla global.vanilla_assets_1b

var sprite = vanilla.spr_a
var obj = vanilla.obj_b
```

### Assets API
`assets_1b` is similar to `vanilla_assets_1b`, but is made for mod assets.

Suppose you had mods with IDs `foo` and `bar`. `foo` has a sprite `spr_a` defined, and `bar` has an object `obj_b` defined.

Then `assets_1b` would look like this:
```js
global.assets_1b = {
  foo : { 
    spr_a : ...
  },
  bar : { 
    obj_b : ...
  }
}
```

Ideal usage, assuming we're writing code for mod `foo`, would be:
```js
#macro assets global.assets_1b.foo

var sprite = assets.spr_a
```

# NOTE
`assets_1b` and `vanilla_assets_1b` are both "beta". There is no guarantee they will be available permanently, or available permanently in the same way.
However, don't be discouraged to adopt them: Any changes will almost certainly require little changes on your end. 


