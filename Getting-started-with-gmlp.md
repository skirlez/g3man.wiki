This page will contain information on how to actually write a gmlp patch for use in your mod.

## Decompiler Settings
First, for writing the patch, you need these decompiler settings in UndertaleModTool:
<img width="693" height="311" alt="image" src="https://github.com/user-attachments/assets/53efdfb3-edf9-4dee-954c-45435685aea2" />

Since gmlp operates on decompiler output, the format needs to be agreed on, so things like line numbers in errors match up for everyone.

"Remove block braces if single line" is *specifically disabled* so you can be sure that an `{` always follows after an `if`, `else`, `while`, etc.

The rest of the options are the same as the default as of 0.8.3.0, for convenience. You should really just disable the option mentioned above.

## Writing the patch

A patch file contains one or more meta-patch section pairs. Here's an example:
```ruby
meta:
targets='gml_Object_obj_player_Create_0'
patch:
write('show_message("hello"')
```
The meta section defines, among other optional variables (See TODO), which code file the following patch section will operate on.
In UndertaleModTool, this is the "Name" field in the code view.

<img width="588" height="142" alt="image" src="https://github.com/user-attachments/assets/67dce78b-4b44-4ad8-b492-f9bdf206a40b" />

You can have two meta-patch pairs in the same file:

```ruby
meta:
targets='gml_Object_obj_player_Create_0'
patch:
write('my_variable = 0')

meta:
targets='gml_Object_obj_player_Step_0'
patch:
write('
show_message("hello in step: " + string(my_variable))
my_variable++
')
```
This is to encourage you to write patches that are focused on doing a specific *thing*, like changing adding a new behavior.
You could name your patch `add_new_behavior.gmlp`, and have it patch the files that it needs.

The alternative is to have a patch for each code file you change, like a `gml_Object_obj_player_Create_0.gmlp` and a separate `gml_Object_obj_player_Step_0.gmlp` but that is much less organized, and doesn't make it clear that the two are connected.

Once you have your patch file written, you need to add it to your mod.
In mod.json, there is a `patches` array field. You can add something like the following:
```json
"patches" : [
    {
        "path" : "(folder with patches OR file)",
        "type" : "gmlp"
    }
],
```
When the mod is applied, g3man will read all patches from `path` if it is a folder, or otherwise it will read the file provided alone.
It is recommended to put your patches in a folder instead of specifying each of them manually.

## Testing the patch

gmlpweb is once again a really good tool here. Paste your patch into it, and the corresponding code entry. If something is wrong with the patch, you will be able to see it directly.

Otherwise, you can open the data.win modified by g3man and check the code file you modified.
