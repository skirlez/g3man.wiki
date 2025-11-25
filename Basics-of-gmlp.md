## gmlp
gmlp stands for GameMaker Line Patch. It is a patching language; gmlp patches are a list of instructions that are executed linearly. There are no branches in the language.

You have a "caret", which sits on a line, and the patch you write tells the caret to which lines it should move to, and what it should write.

We'll be using this code for the following examples:
```gml
a = 0
b = 0
c = 0
```

Here's an example patch that inserts a line:
```php
move_to(2)
write('show_message("After b assignment")')
```
This program moves the caret to line 2 and writes something after it using the `write()` operation.
so the code becomes:
```gml
a = 0
b = 0
show_message("After b assignment")
c = 0
```

This is technically sufficient for any patch you may want to make. However, doing patches like this is a really bad idea
if you want to maintain your patch in the future. **You should basically never use `move_to(line)`.**

Instead, most of the time you want to use `find_line_with(str)`. Here's an equivalent patch:
```php
find_line_with('b = 0')
write('show_message("After b assignment")')
```
Now that is much more readable.

If you take advantage of gmlp's full arsenal of operations and features, your patches will be more maintainable, and more compatible in the future.

## Language Basics

Every gmlp patch section essentially tells a caret where to move and where to write.

Every gmlp patch section has a list of "operations", which either do something to the caret, or write text.

Operations are executed/called with the following pattern `operation_name(arguments)`

### Strings
Some operations require strings, like `find_line_with(str)`

Strings in gmlp start and end with the single quote: `'`
(This is because it is not a character used in gml)

Strings in gmlp can be multi-line. This is valid:
```php
write('
a = 0
b = 0
c = 0
')
```

You may mark a string as a regular expression (when it makes sense) by including an `r` before the `'` character:
```js
find_line_with(r'\d+')
```






