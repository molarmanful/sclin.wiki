sclin's program structure is rather strange. By default, only the first line of each program is executed; however, several commands allow sclin programs to access and execute other lines.

Some examples - here, only the first line is executed:

```
1 1+
2 2+
=> 2
```

Here, both lines are executed with the help of `;`, which executes the next line:

```
1 1+ ;
2 2+
=> 2 4
```

Basing program execution around lines enables some pretty cool abstractions. Program flow can weave between lines like so:

```
1 1+ ; 3 3+
2 2+
=> 2 4 6
```

Anonymous recursion is also effortless thanks to `@`, which executes the current line:

```
1 1+ @
=> 2 2 2 2 ...
```

_**HINT**: Use the `-v` ("verbose") flag to see this stack grow recursively!_

Same with mutual recursion, this time using `;;` to execute the previous line:

```
1 1+ ;
2 2+ ;;
=> 2 4 2 4 ...
```

I'm honestly still not 100% sure why I kept this artifact of a design decision from lin, but it is surprisingly ergonomic to work with, and it is - in my opinion - a wonderful mechanic that meshes well with the sclin philosophy.