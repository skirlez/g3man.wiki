GMLP stands for GameMaker Line Patch. GMLPv2 is the second iteration of this idea.

GMLPv2 patches are essentially Lua files. When your mod is applied, the following things happens:

- g3man runs all the Lua files you give to it
    - The Lua files can really only call `g3man.patch`, to which you provide a callback.
    - This is referred to as a **patch intent** (Since it only signals to g3man that you want to make some changes to a file).
- g3man calls your provided callbacks at some later point in the mod application process.
    - This is referred to as **realization** of patch intentions.


Here's what GMLPv2 patches are structured like:

```lua
local g3man = require "g3man"

-- this code will run when g3man reads this mod's patches.
-- you can technically print here
print("here")

g3man.patch("code_entry_name", function(t)
    -- patch code goes here. g3man will call this at some point later in the process
    -- you can print here as well
    print("here as well")
end)
```

## Example
Say you had a code file like the following:
```gml
a = 0
b = 0
c = 0
d = 0
```

In order to write something after `b = 0`, you could use the following patch:

```lua
local g3man = require "g3man"

g3man.patch("code_entry_name", function(t)
    local i = 1
    i = t:find_line_with(i, 'b = 0')
    t:write(i, 'after_b()')
end)
```

- `t` is an object provided to you in the callback. It represents your target file.

- `find_line_with` is a method of `t`. It accepts two parameters: which line to start looking from, and a substring to look for.
It returns the line number of the first line it found, or aborts the patch if no line was found. (Toggleable behavior! You can choose to handle errors instead. See TODO)

- `write` is another method of `t`, which accepts two parameters as well: Which line to write after, and what to write.


So, the resulting code file will look like this:

```gml
a = 0
b = 0
after_b()
c = 0
d = 0
```



