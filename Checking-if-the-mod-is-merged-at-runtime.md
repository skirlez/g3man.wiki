Some mods, like Void Stranger Endless Void, can be run standalone (unmerged) or merged. It can do this because, as a level builder, the level editor code is completely separate from the rest of the game.

It does need to know if the game is merged or not while running, for example, to prevent the player from actually *playing* any level, since the vanilla game code is obviously not actually present while running standalone.

A solution to this is to check for the asset index of any object from the vanilla game:
```gml
global.is_merged = (asset_get_index("obj_game") != -1)
```
`obj_game` is one of the objects in Void Stranger. In an unmerged context, this returns -1, making `global.is_merged = false`.
In a merged context, this will make `global.is_merged = true`.

Afterwards, you can use `global.is_merged` whenever needed.

