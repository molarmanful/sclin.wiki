The `.` in sclin is rather versatile in that its behavior is based on what it precedes. Here are the rules:

# Ending a Line

Synonymous with `;` - executes the next line.

```
1 1+.
2 3*
-> 2 6
```

# Before a Command

Takes the top of the stack and pairs it with the command to create an `FN`.

```
1.+
-> (1 +)
```
```
[1 2 3] 2.*.map Q
-> [1 2 3] [2 4 6]
```

# Before a String

Processes the string's escapes.

```
"asdf\n1234"n>o ."asdf\n1234"n>o
-> asdf\n1234
asdf
1234
```

# Otherwise

Simply pushes to the stack.