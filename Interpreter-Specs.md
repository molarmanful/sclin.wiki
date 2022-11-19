During runtime, sclin represents each evaluation step as an `ENV`, which encapsulates the stack, scope, queue of commands, etc. into a thread-safe container. `ENV` can be thought of as a snapshot of the program at a certain point in evaluation. Most properties recorded by `ENV` are immutable; for example, the stack is backed by a Scala `Vector`, and the local scope is backed by an immutable `Map`. The two exceptions are the global scope and line cache, both of which are backed by thread-safe `TrieMap`s.

`ENV`'s immutable properties make for a surprisingly pleasant implementation of sclin's underlying mechanics, especially when working with pure code (i.e. without side effects). For instance, when a sclin function finishes evaluating, the interpreter simply rolls back to the outer `ENV`, only altering the stack if necessary. The `Q` builtin exemplifies this concept wonderfully:

```
1 2 4 8=$n ( $n 5* + \clr dip dup =$n ) Q
=> 1 2 4 44
```

Referring to the above code, let's designate the `ENV` before the `Q` evaluation as `e1`. `e1` looks something like:

```
== e1 ==
Stack: 1 2 4
Scope:
  n = 8
```

We'll designate the final `ENV` inside the `Q` evaluation as `e2`, which ends up as:

```
== e2 ==
Stack: 44
Scope:
  n = 44
```

Once the `Q` finishes, the interpreter rolls back to `e1` while taking `e2`'s top of stack and pushing it to `e1`'s stack. As a result, the final `ENV` looks like:

```
== e3 ==
Stack: 1 2 4 44
Scope:
  n = 8
```

This is how sclin facilitates functional purity, even though transitioning from `ENV` to `ENV` may give the illusion of the stack mutating.

Although sclin makes it easy to access side effects like the global scope and I/O, you should try to ensure that side effects occur in moderation under controlled circumstances. Doing so will make it easier to predict and reason through sclin code.