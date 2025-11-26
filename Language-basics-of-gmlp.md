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