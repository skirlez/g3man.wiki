This page will discuss the concept of scopes in gmlp

## Scopes

By default, a caret has the scope of the whole file. This means it can write everywhere in the file.

However, you can purposefully limit the area your caret can be in. For example:

```gml
if (condition) 
{
    foo(); // <--- caret is here
    foo();
}
foo();
foo();
```

Say you only want to write something before each `foo()` call inside the if's scope.

You can limit the caret to the current scope by doing `enter_scope()`:

```gml
enter_scope()
```

And now, effectively, for your caret, the file looks like this:
```
line 0: {
line 1:    foo();
line 2:    foo();
```

So, you can use `find_all_lines_with()` and not worry about any carets ending up outside the scope.

You can also use `move_to` more reliably, because the line numbers will not change if only the code surrounding the scope changes.


## Exiting scopes

You can use `exit_scope()`.