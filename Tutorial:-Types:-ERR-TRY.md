## `ERR`

`ERR` is sclin's error type. It encapsulate 2 strings: one denoting type and
another denoting message.

All `ERR`s are falsy.

```sclin
"TYPE""error message">E
```

## `TRY`

`TRY` represents a computation that may succeed or fail.

Failed `TRY`s are falsy; successful `TRY`s are truthy.

```sclin
"success">!?
"FAIL""failed">E >!?

"success">!+
"failed">!-

( 2 1/ )!
( 1 0/ )!
```

You can use functions like `map`, `mapf`, `fltr`, `each` to manipulate the
contents of the `TRY`.

```sclin
"try"@# [.
  () ( "success"n>o ) ,.
  () ( "fail"n>o ) ,.
]: ??#

#try.
  ( "1">N )! ( =$a. ) mapf
  ( "0">N )! ( =$b. ) mapf
  ( $a $b / )!
```
