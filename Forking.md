This page will discuss the concept of "forking" operations in gmlp.

## Forking

In previous pages, gmlp was described as a patch language that moves a caret around, and tells it where and what to write. This is only half-accurate.

You can actually have several carets at once.

Operations that "duplicate" your current caret are called "forking" operations. After a forking operation, all the following operations will be done ***for every caret that exists***.

Let's use this code as an example:
```gml
foo();
foo();
foo();
```

Let's say we want to write before every invocation of foo. We can use the forking operation, `find_all_lines_with(str)`.
```php
find_all_lines_with('foo()')
write_before('bar()')
```
To produce:
```gml
bar();
foo();
bar();
foo();
bar();
foo();
```

Each caret gets to maintain its own [Scope](https://github.com/skirlez/g3man/wiki/Scopes).

## Unifying

There are several ways to unify carets together.
If two carets land on the same line, they are automatically unified (with the new caret having the wider scope of the two, if they had different scopes).

For example:
```gml
foo();
foo();


a = 0;
```

```php
find_all_lines_with('foo()')
write_before('bar()')

find_line_with('a = 0')
write('b = 0')
```

Will produce:
```php
bar();
foo();
bar();
foo();


a = 0;
b = 0;
```

`move_to_start(), move_to_end(), move_to(line)` will all do this for the same reason.

You can also unify by using [`consolidate_into_top(number)`](https://github.com/skirlez/g3man/wiki/List-of-Operations#consolidate_into_topnumber) or [`consolidate_into_bottom(number)`](https://github.com/skirlez/g3man/wiki/List-of-Operations#consolidate_into_bottomnumber)