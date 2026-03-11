## NOTE
This page is meant for g3man version 6, which is not yet out.

# g3man Game API
g3man offers its own API objects. Mods can request that the g3man API be available by [importing](https://github.com/skirlez/g3man/wiki/Dependencies-and-API-Objects) it:

```json
"imports" : [
  "g3man_6"
]
```

Right now the only available API object is `g3man_6`.

After declaring the import and applying the mod, g3man will insert some global initialization code to declare its API object.

## API object fields

### `disabled_mods`

String array containing all mods disabled by the user. They are still in the profile folder, so still accessible to the game. Mods that interact with other mods can utilize this array to know which folders aren't disabled.

### `profile_id`

ID of the profile that is currently applied.

