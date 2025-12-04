## Language Basics

Every gmlp patch section essentially tells a caret where to move and where to write.

Every gmlp patch section has a list of "operations", which either do something to the caret, or write text.

Operations are executed/called with the following pattern `operation_name(arguments)`

Like most programming languages, gmlp is broken down into tokens, and the exact formatting for an operation doesn't matter so long
as they appear in order.
```php
operation_name(arguments)
```
is equivalent to
```php
operation_name(
arguments)
```
and is equivalent to
```php
operation_name
(

arguments

)
```

gmlp 

### Strings
Some operations require strings, like `find_line_with(str)`

Strings in gmlp start and end with the single quote: `'`
(This is because it is not a character used in gml)



If you actually wish to write the `'` character, you may **escape** it with `\`
```php
write('show_message("Don\'t wait, Don\'t wait."')
write('show_message("Especially, the don\'t."')
```

You may mark a string as a regular expression (when it makes sense) by including an `r` before the `'` character:
```php
find_line_with(r'\d+')
```

Strings in gmlp can be multi-line. This is valid:
```php
write('
a = 0
b = 0
c = 0
')
```