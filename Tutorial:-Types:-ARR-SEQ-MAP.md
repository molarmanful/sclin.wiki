# `ARR`

Backed by a Scala `Vector`, `ARR` is a general-purpose collection equivalent to lists/arrays in other languages.

```
[1 2 3 4]
[8 "asdf" ( 1+ 3* )]
[[1 2 [3 4]] 5 6]
```

# `SEQ`

`SEQ` is backed by a Scala `LazyList`. Unlike `ARR`, `SEQ` is a lazy collection, meaning that computations on `SEQ` are only executed when necessary. This allows for abstract representations of very large or even infinite lists - at the minor inconvenience of not being able to directly view the computations.

```
$W
1rep
```

A common pattern to get an idea of what's in the `SEQ` is to use `tk` ("take") and `>A` ("to `ARR`):

```
$W 10tk >A
=> [0 1 2 3 4 5 6 7 8 9]
```

# `MAP`