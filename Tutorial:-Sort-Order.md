When performing comparisons, sclin decides sort order as follows:

- `UN`
- `$F`
- Noncomparable falsy values
- Comparable values:
  - `NUM`s and `DBL`s compare numerically.
  - `STR`-like and `SEQ`-like types:
    - Falsy values equal `NUM(0)` during comparison.
    - Other values compare lexicographically.
  - With mixed-type comparisons, `STR`-like/`SEQ`-like values take precedence
    (i.e. `NUM`s/`DBL`s convert accordingly).
  - Other types convert to `$T` or `$F` depending on their truthiness.
- Noncomparable truthy values
- `$T`
