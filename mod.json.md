# mod.json

A mod.json defines a mod.
In a mod with a GameMaker project, it is found in `g3man/base/mod/mod.json`. In a mod without a GameMaker project, it is in the root (initial) directory.

# Mandatory fields

### `mod_id`
The mod's ID.

### `display_name`
Human friendly mod name

### `version`
A [SemVer](https://en.wikipedia.org/wiki/Software_versioning#Semantic_versioning) field. <br>
(You provide the version as `x.y.z`, where x, y, and z are integers.)

### `target_patcher_version`
The target g3man patcher version. This is just a number that goes up by one every time it updates.
This field is used for backwards compatibility purposes.

# Optional fields

## Metadata

### `description`
The mod's description
(Not used right now)

### `icon_path`
Path to the mod's icon image
(Not used right now)

### `credits`
A string array of people who have worked on the mod
(Not used right now)

### `page`
A string URL for the mod's page
(Not used right now)

### `source`
A string URL for the mod's source code
(Not used right now)

### `emails`
A string array of emails belonging to the authors of the mod
(Not used right now)
