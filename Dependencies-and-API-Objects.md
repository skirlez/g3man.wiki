# NOTE
This page is meant for g3man version 6, which is not yet out. These features are all being worked on.


# API Objects
Library mods can provide what are called "API objects": They create a global struct like `global.libraryname`, and provide assets through it, like `global.libraryname.func1`, `global.libraryname.func2`, `global.libraryname.some_sprite`, etc. This is nicer for g3man mods, as you don't need to access the library's functions with `asset_get_index` this way.

Additionally, API objects can be *versioned*: i.e, `global.libraryname_3` for the third iteration of the API, or `global.libraryname_5_1_2` if you enjoy SemVer.

If a library provides such API objects, then mods depending on an older version of the library can still work with newer versions, provided that the library still creates and maintains `global.libraryname_3`. Versioning is just a convention though, and is not enforced, but it's a good idea to do so.

What's so nice about this is that you can create a macro, like
```gml
#macro libraryname global.libraryname_3
```
to abstract all of this away.


## Imports
In `mod.json`, you can declare that your mod *needs* an API object to run using the `"imports"` field.
For example:
```json
"imports": [
  {
    "name" : "libraryname_3",
    "contingency_type" : "suggest",
    "contingency": {
      "mod_name" : "Library Name",
      "link" : "(link to download this library)"
    }
  }
],
```
This import entry contains the name of the desired API object (`"libraryname_3"`). 
In case it is missing, it defines a "contingency". Right now the only supported contingencies are `"suggest"` (which displays a message to the user, telling them to download some mod that provides the required API object, and giving them the link to it) and `"give_up"` (which just gives up)

In the future we could potentially have a `"autoinstall"` contingency, for example.

You can also define imports like this:
```json
"imports": [
  "libraryname_3"
],
```
Which will automatically give them the `"give_up"` contingency. I would only recommend this for the [g3man Game API](https://github.com/skirlez/g3man/wiki/g3man-Game-API), as that import cannot fail.

## Exports
This is how you can tell other mods which API objects you provide.
Example:
```json
"exports": [
  "libraryname_1",
  "libraryname_2",
  "libraryname_3",
  "libraryname_4"
],
```


# Depending on a Specific Mod
Sometimes, instead of depending on a mod for its functionality, you may actually want to depend on a mod because you specifically want its implementation. (For example, if you want to patch one of the mod's code files).

You can do so with the `depends` field from `mod.json`.

## The `depends` field
You can declare dependencies in g3man, so that your mod will not run unless all required dependencies, using the "depends" array in `mod.json`.

Each element of the array is an object with 3 fields:
### `mod_id` 
The ID of the mod you're dependent on

### `versions`
SemVer Version requirements.

SemVer is the versioning scheme all g3man mods use. It is of the form x.y.z, where x is known as the Major version, y is the Minor version, and z is the Patch version.

There are 6 types of requirements:

- Exactly Equals `=x.y.z`: Matches any mod with this version exactly.
- Roughly Equals `~x.y.z` or just `x.y.z`: Matches any mod with major `x`, minor `y`, and at least patch `z`.

The other 4 are Greater `<`, Greater Equals `<=`, Lesser `<`, and Lesser Equals `<=`, and work like you'd expect.

A mod must meet *any* of the version requirements to fulfill the dependency.

Note that you are allowed to "shorten" these requirements, for example: `x.y` is equivalent to `x.y.0`, and `x` is equivalent to `x.0.0`.

### `order`
Where the dependency should be in the order, relative to us.
Can be either `before_us`, meaning above, or `after_us`, meaning below in the list.
You can also put in `irrelevant` if it doesn't matter.

Example:
```json
"depends" : [
    {
      "mod_id" : "library_id",
      "versions" : ["2.0", "2.1"],
      "order" : "irrelevant"
    }
],
```
Here, the version requirements are equivalent to:
```
["~2.0.0", "~2.1.0"]
```
will match:
```
2.0.0
2.0.65
2.1.5
```
and will reject:
```
1.9.9
2.2.1
```


## The `breaks` field
Works exactly like the `depends` field, but any mod that matches here will instead cause your mod *not* to run. You can use this with mods that you know are completely incompatible to avoid the headache for users.

## The `suggests` field
Works exactly like `depends` and `breaks`, except does nothing. You can fill in this field for dependencies that provide auxiliary functionality if present.


