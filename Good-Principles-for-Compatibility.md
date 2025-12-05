## Good Principles for Compatibility

This page will contain a few tips on how to make your mod's patches as compatible with other patches as possible

### Overriding ifs
Say you have some if like:
```gml
if (condition) 
{
  // code here...
}
```
If you want to remove or override it entirely, you COULD use `write_replace`... But if another mod tries to do the same, there will be a patch conflict.

Instead, use `write_and_condition`:

```php
find_line_with('if (condition)')
// if you want to remove the if
write_and_condition('false')

// if you want to override the if entirely with your own condition
write_and_condition('false')
write_or_condition('my_condition') 
```
In case two mods try to override the if in this way, the one with the highest priority will win out.

### Extending else-if-else chains
Say you have some if like:
```gml
if (condition) 
{
  // code here...
}
```

If you would like to add an `else` or an `else if`, you COULD do something like:
```php
write('
else if (whatever) 
{
	// code...
}
')
```
But imagine that another mod's patch does a `write` on that line, and it happens to end up above your write. You may end up with a statement in-between the `if {}` and the `else`,
which would cause a patch error:
```gml
if (condition) 
{
  // ...
}
show_message("statement inserted by other mod")
else if (whatever) // <------------ can't have else here!
{ 
	// ...
}
```

To guarantee a safe order, you have two operations: `write_else` and `write_else_if`.
In short, if you use them, they guarantee that the case that was demonstrated cannot happen.

So instead of the patch snippet from earlier, you would do:
```php
write_else_if('(whatever) 
{
	// code...
}')
```

`write_else` specifically opens up an `else` block without an if, so it would end an if-else chain.
If two mods use `write_else`, it'll put them in the same `else` block (with respect patch priority/mod order).

You would use `write_else` like:
```php
write_after_else('
	// more code...
')
```
Combining those last two patches, no matter their priority, the result should look like this:

```gml
if (condition) 
{
  // code here...
}
else if (whatever)
{
	// code...
}
else
{
	// more code...
}
// <---- any normal write() on the last brace of the if would go here 
```

