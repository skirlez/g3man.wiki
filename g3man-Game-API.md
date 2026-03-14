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

This import is special in the sense that g3man itself will include the code to create the API objects only if any mod imports it. It's also why I recommend declaring it as seen above, with no contingency, because it cannot fail.

## API object fields

### `disabled_mods`

String array containing all mods disabled by the user. They are still in the profile folder, so still accessible to the game. Mods that interact with other mods can utilize this array to know which folders belong to disabled mods.

### `profile_id`

String ID of the profile that is currently applied. This allows you to access the current profile folder without using the `g3man_applied_profile` symlink/junction, by going to `"g3man/(the current profile ID)`".

