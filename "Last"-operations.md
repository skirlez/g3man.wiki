# "Last" operations

`write` and `write_before` have two, seemingly identical, matching operations: `write_last` and `write_before_last`.

If you try them out in gmlpweb, in most cases they will both produce the same output.

The difference is in the *order* those operations are applied per-line: The "last" operations will only appear after all the non-"last" operations.

For example, the following gmlp:
```js
write('1')
write_last('2')
write('3')
write_last('4')
```
Will write:
```gml
1
3
2
4
```
'1' and '3' are both applied first, then '2' and '4'.

## When to Use Them

Imagine you want to wrap some block of code with braces, for example:
```gml
a = 0
b = 0
c = 0
```

In order to predicate it on some condition for example. 
And let's say you *also* want to add a line to the end of the new block.

You may try:
```js
find_line_with('a = 0')
write_before('if (my_condition) {')
find_line_with('c = 0')
write('f = 0')
write('}')
```

The output will be as expected, if it's just your mod: All good.
```gml
if (my_condition)
{
    a = 0
    b = 0
    c = 0
    f = 0
}
```

But if another mod, with higher priority than you, tries to do the same - predicating the block on another condition, and adding a line:
```js
find_line_with('a = 0')
write_before('if (other_condition) {')
find_line_with('c = 0')
write('g = 0')
write('}')
```

The output will be

```gml
if (other_condition)
{
    if (my_condition)
    {
        a = 0
        b = 0
        c = 0
        g = 0
    }
    f = 0
}
```

This is *not* what you intended to do! You wanted your extra line to execute only if the condition you set up, `my_condition`, is true,
but `f = 0` may run even when it isn't true.

### So what's happening here?

Since your mod has the lowest priority, its `write()` calls end up applying last.
So the braces (and final lines) are mismatched between the two mods:

```gml
{ // <--- other mod wrote
 { // <--- you wrote
 } // < --- other mod wrote
} // <-- you wrote
```
For each brace one opens, the other closes.

### How to solve this

Mods need a way to communicate that they actually want priority to apply the other way for an operation - 
and that is exactly what the "last" operations are for.

If you replace the closing brace and line `write` calls with `write_last` like:
```
write_last('f = 0')
write_last('}')
```
Other mod:
```
write_last('g = 0')
write_last('}')
```

You will get:
```gml
if (other_condition)
{
    if (my_condition)
    {
        a = 0
        b = 0
        c = 0
        f = 0
    } 
    g = 0
}
```
Consequently, the braces will be:
```gml
{ // <--- other mod wrote
 { // <--- you wrote
 } // < --- you wrote
} // <-- other mod wrote
```

As intended by both of you.

In this specific example, it's only necessary for the higher priority mod to use `write_last` - it doesn't matter if your mod uses it, because
one the other mod does, it'll write its brace after yours. **But priority is not guaranteed!**

I hope this is enough to show why, when you are closing your own brace, it's important to use a "last" operation - either at the closing write operations as demonstrated, but doing so at the beginning writes also works (the important thing is that it switches between non-last and last.) If you follow this guideline, your patch will not be able to create such problems.