# mod.json

A mod.json defines a mod.
Relative to a project's Frida root, it is found in `base/(mod's ID)/mod.json`.

# Mandatory fields

## `mod_id`
The mod's ID.

## `display_name`
Display name for users to read

## `version`
A [SemVer](https://en.wikipedia.org/wiki/Software_versioning#Semantic_versioning) field. <br>
(You provide the version as `x.y.z`, where x, y, and z are integers.)

## `target_g3man_version`
The target g3man patcher version. This is just a number that goes up by one every time it updates.
This field is used for backwards compatibility purposes.


# Optional fields

## `datafile_path`
Which datafile this mod should merge into the game when this mod is applied.

Usually: a g3man Frida project is configured to place a datafile named `mod_data.win` into the mod's folder, and this field is set to `"mod_data.win"`, so it ends up getting merged.

## `patches`
An array of blocks like so:
```js
"patches" : [
    {
        "type" : "(patch type)",
        "path" : "(file or folder)"
    }
]
```

`type` is the patch type. It can be either `gmlp` or `gmlpv2`.

`path` is either a single patch file, or a folder if you want to run every patch inside that folder.

## `xdelta_patches`
See this page: https://github.com/skirlez/g3man/wiki/Utilizing-Xdelta-patches

## `imports` and `exports`
See the corresponding sections, [Imports](https://github.com/skirlez/g3man/wiki/Dependencies-and-API-Objects#imports) and [Exports](https://github.com/skirlez/g3man/wiki/Dependencies-and-API-Objects#exports).

## `depends`, `breaks`, and `suggests`
See this section: [Depending on a Specific Mod](https://github.com/skirlez/g3man/wiki/Dependencies-and-API-Objects#depending-on-a-specific-mod)  

## `pre_merge_script_path`, `post_merge_script_path`, `pre_patch_script_path`, `post_patch_script_path`
Paths to C# scripts that can be run at various points during mod application.

No documentation for this yet, but here are two examples of how this is utilized: 
1. https://github.com/skirlez/void-stranger-endless-void/blob/main/g3man/base/ev/post_merge.csx
2. https://github.com/skirlez/nubbys-forgery/blob/main/g3man/base/forgery/on_merge.csx

## `description`
The mod's description

## `credits`
A string array of people who have worked on the mod

## `namespacing`

You can exclude certain functions from being namespaced using this field. For example:
```json
"namespacing": {
    "type": "exclude",
    "list": ["foo", "bar"]
}
```
This will exclude functions/scripts `foo` and `bar` from being automatically namespaced.

For prefixes:
```json
"namespacing": {
    "type": "exclude_prefix",
    "list": ["ab", "cd"]
}
```
This will exclude functions/scripts that have any of the prefixes in the list from being automatically namespaced, e.g. `"ab_foo"`, `"cd_bar"` will not be namespaced.

If you really need to, you can also disable namespacing like so:
```json
"namespacing": {
    "type": "none",
}
```
