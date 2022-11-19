# `NUM`

Numbers in sclin are backed by [Spire](https://typelevel.org/spire/) `Real`s, allowing for robust exact and inexact representation of arbitrarily large/precise real numbers. These numbers retain exactness for all integer, rational, and even trigonometric numbers; they only become inexact when dealing with irrational roots.

0 is falsy, all other numbers are truthy.

```
1234
2.512934898123419
.8
$PI
```

# `TF`

`TF` is sclin's Boolean type, primarily used as a return type and when dealing with JSON. `TF`s are perhaps less useful in sclin than in other languages because each sclin type already has inherent truthiness and falsiness.

```
$T
$F
```

# `STR`

Pretty much self-explanatory. Adding a `.` in front of the string makes it possible to include escape characters.

```
"Hello, world!"
"escaping quotes: \"how it's done\""
."this is a newline: \n"
```

# `FN`

The equivalent to lambdas or anonymous functions in other languages. `FN`s represent their code as a parsed list; this allows them to be manipulated in a variety of strange ways seldom found in other languages.

```
( 6+ 5- 4* 3/ )
( "hello " swap ++ )
\map
```

# `CMD`

`CMD`s are almost exclusively used internally by sclin to distinguish between commands. Documentation of built-in commands can be found [here](https://github.com/molarmanful/sclin/blob/main/sclin-docs/commands.md).

```
+
map
()
```