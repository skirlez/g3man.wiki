## `move_to(line)`
Unifies all carets and moves to a line.

If the caret moves outside of its scope, it will be removed.

Example:
```php
move_to(67)
```

## `move(amount)`
Moves all carets by `amount`.

If a caret moves outside of its scope, it will be removed.

Examples:
```php
move(6)
move(-3)
```


## `find_line_with(str)`
For each caret that currently exists, look for the next line that contains `str`. If `str` is a regex string, look for the next line that matches it.

If a caret can't find any line matching `str`, it will be removed.

For multi-line strings, if one is found in the lines ahead, it will put the caret on its first line.
It is worth mentioning that for a multi-line string you also need to include any indentation present in the code you're looking at. (This may change in the future)


Examples:
```php
find_line_with('123')
find_line_with('
a = 0
b = 0
c = 0
')

```
```ruby
find_line_with(r'\d+')
```

## `reverse_find_line_with(str)`
Identical to `find_line_with(str)`, but the direction carets look in is reversed.

## `find_all_lines_with(str)`

This is a forking function, meaning it will duplicate the currently existing caret.
It works in the same way that `find_line_with(str)` does, but instead of finding just the next line, it finds *all* the lines that match `str`. For each of those, it puts a new caret on that line.

Example:
```php
find_all_lines_with('foo()')
write_before('bar()')
```
This will write `bar()` before any invocation of `foo()` found after the current caret(s).

## `reverse_find_all_lines_with(str)`
Identical to `find_all_lines_with(str)`, but the direction carets look in is reversed.

## `consolidate_into_top(number)`
Removes all carets but the top `number` ones (those on the lowest line numbers).

Example:
```php
find_all_lines_with('foo()')
consolidate_into_top(2)
// Now we are only dealing with the first two invocations of foo()
```
## `consolidate_into_bottom(number)`
Identical to `consolidate_into_top(number)`, but only keeps around carets on the highest line numbers.

## `enter_scope()`
Limits all carets to the scope they are currently in.

For example:
```gml
a = 0
{
   b = 0 // <--- caret is on this line
   c = 0
   d = 0
}
e = 0
```
running `enter_scope()` will mean that for this caret, effectively:

`move_to_start()` moves it to the `{`

`move_to_end()` moves it to `d = 0`

`find_line_with('e = 0')` **will not work** as it is outside the scope

In large code files with repeated reuse of variables and patterns, this could be useful by restricting the caret to some area of interest.

## `exit_scope()`
Makes it so all carets' scopes are set to be the whole file again, as they are when the patch execution begins.

## `skip_scope()`
Moves every caret to the end of the next scope.


Example:
```gml
// <--- caret is here
a = 0
{
b = 0 // <--- or here
c = 0
}
```
after running `skip_next_scope()`:

```gml
a = 0
{
b = 0
c = 0
} // <--- caret is here
```
