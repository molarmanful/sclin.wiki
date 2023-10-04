# `NUM`

`NUM`s in sclin are backed by [Spire](https://typelevel.org/spire/) `Real`s, allowing for robust exact and inexact representation of arbitrarily large/precise real numbers. These numbers retain exactness for all integer, rational, and even trigonometric numbers; they only become inexact when dealing with irrational roots.

0 is falsy; all other `NUM`s are truthy.

```
1234
2.512934898123419
.8
$PI
```

# `DBL`

`DBL` is sclin's double-precision floating point type. Compared to `NUM`s, `DBL`s trade precision for speed, allowing for much faster computations when precision is not a concern.

0 is falsy; all other `DBL`s are truthy.

When operating on both `DBL`s and `NUM`s, `NUM`s convert to `DBL`s.


```
1234D
2.512934898123419D
.8D
$PI D
```

# `TF`

`TF` is sclin's Boolean type, primarily used as a return type and when dealing with JSON. `TF`s are perhaps less useful in sclin than in other languages because each sclin type already has inherent truthiness and falsiness.

`$T` and `$F` convert to `0` and `1`, respectively.

```
$T
$F
```

# `STR`

Pretty much self-explanatory. Adding a `.` in front of the string makes it possible to include escape characters.

Empty `STR` is falsy; all other `STR`s are truthy.

```
"Hello, world!"
"escaping quotes: \"how it's done\""
."this is a newline: \n"
```

Multiline `STR`s can be created with the help of ``` ` ```:

```
``
1 2 3
4 5 6
`
=> "1 2 3\n 4 5 6"
```

This consumes subsequent lines until a line with the specified query is found (in this case, ``` ` ```). Another example:

```
`#a
asdf
qwer
#a "ty"++
=> "asdf\nqwerty"
```

A quirk of this `STR` builder is that the line that matches the query will execute in full after the `STR` is constructed. In the above examples, ``` ` ``` and ```#a``` do not do anything, but something like this would still work:

```
`__
asdf
qwer
__ "ty"++
=> "rewq\nfdsaty"
```

# `FN`

Loosely equivalent to lambdas or anonymous functions in other languages. `FN`s represent their code as a parsed lazy list; this allows them to be manipulated in a variety of strange ways seldom found in other languages.

Empty `FN` is falsy; all other `FN`s are truthy.

```
( 6+ 5- 4* 3/ )
( "hello " swap ++ )
\map
```

The lazy list representation makes it possible to have "infinite" functions.

```
1 ( 1+ dup n>o ) cyc #
```

Function arguments can be simulated via `->` or `)=`:

```
( \a -> \a 1+ )
(( a b )= $b $a * )
```

Each `FN` contains data on which file and line number they were created at so that multi-line/multi-file commands can work properly.

`FN`s are almost identical in behavior to `SEQ`s, except for that fact that `FN`s don't vectorize.

# `CMD`

`CMD`s are almost exclusively used internally by sclin to distinguish between commands. Documentation of built-in commands can be found [here](/Commands.md).

```
+
map
()
```

Some `CMD`s have special functionality when evaluated.

- `CMD`s starting with `#` are simply ignored.
- `CMD`s starting with `\` are converted to `FN`; `\map` becomes `( map )`.
- `CMD`s starting with ``` ` ``` begin building multiline strings.
- `CMD`s starting with `$` and `=$` get and set local variables, respectively.
- `CMD`s starting with `$$` and `=$$` get and set global variables, respectively.
- `CMD`s containing exclusively `()[]{}` are split into multiple `CMD`s, one individual bracket per `CMD`.

A more subtle thing to keep in mind is that `CMD`s containing `()[]{}` are treated as brackets when building `FN`s. This allows for interactions like `)~` in `( 1 1+ )~` to evaluate properly.

`CMD` truthiness mirrors that of `STR`.