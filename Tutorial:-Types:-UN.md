## `UN`

Analogous to `undefined`/`null`/`nil` in other languages. Another way of thinking
about `UN` is: assuming all sclin types are `Maybe ANY`, `UN` is `Nothing` and
the other types are `Just ANY`.

```sclin
UN
```

`UN` is falsy, and generally converts falsily to other types.

```sclin
[ \>? \>N \>S \>A ] ( UN swap # ) map ,_
=> [$F 0 "" []]
```
