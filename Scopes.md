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

## Writing
Just like you can't `write_before` on the file's start, you can't `write_before` inside line 0 of a scope for consistency.


You also can't `write_before` on the **line immediately following a scope, even if you haven't entered it**.
Take this for example:

```gml
if (condition) 
{
    foo(); 
    foo(); // <--- position 1
} // <--- position 2
foo();
foo();
```

Position 2 immediately follows a scope. Trying to `write_before` on it will cause this error:
```
Invalid use of "write_before" on line 5, which is the line of the closing brace of a scope; you must use "write" on the previous line if you wish to write inside that scope.
```

The reason this check exists is because, if it didn't, you would not be able to be the last mod to write on the last line of a scope, if you were writing from within the scope.

Even if you're the highest priority mod, any lower priority mod could write into the scope "from the outside", so to say, and their line will end up later than yours.

