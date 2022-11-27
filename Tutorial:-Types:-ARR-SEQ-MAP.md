# `ARR`

Backed by a Scala `Vector`, `ARR` is a general-purpose collection equivalent to lists/arrays in other languages.

Empty `ARR`s are falsy, all other `ARR`s are truthy.

```
[1 2 3 4]
[8 "asdf" ( 1+ 3* )]
[[1 2 [3 4]] 5 6]
```

# `SEQ`

`SEQ` is backed by a Scala `LazyList`. Unlike `ARR`, `SEQ` is a lazy collection, meaning that computations on `SEQ` are only executed when necessary. This allows for abstract representations of very large or even infinite lists - at the minor inconvenience of not being able to directly view the computations.

Empty `SEQ`s are falsy, all other `SEQ`s are truthy.

```
$W
1rep
```

A common pattern to get an idea of what's in the `SEQ` is to use `tk` ("take") and `>A` ("to `ARR`"):

```
$W 10tk >A
=> [0 1 2 3 4 5 6 7 8 9]
```

# `MAP`

`MAP` is a collection of key-value pairs backed by a Scala `VectorMap`. Each key-value pair is represented as a length-2 `ARR`, which is automatically collected inside `{` `}`. `MAP`s preserve insertion order.

```
{ ["a" 1] ["b" 2] ["c" 3] }
{ "a" 1, "b" 2, "c" 3, }
```

Multiline strings can also be parsed into `MAP`s using `>>M`. After each line is executed, the top 2 items on each iteration's stack become the key-value pair.

```
`>>M
  "a" 1
  "b" 2
  "c" 3
>>M
```