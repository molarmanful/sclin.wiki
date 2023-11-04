When performing comparisons, sclin decides sort order as follows:

- `UN`
- `$F`
- "Regular types":
  - Falsy equals `NUM(0)` during comparison.
  - `NUM`s and `DBL`s compare numerically.
  - `STR`-like and `SEQ`-like types:
    - Otherwise, compare lexicographically.
  - With mixed-type comparisons, `STR`-like/`SEQ`-like takes precedence (i.e.
    `NUM`s/`DBL`s convert accordingly).
  - Other types convert to `NUM(0)` or `NUM(1)` depending on their truthiness.
- `$T`
