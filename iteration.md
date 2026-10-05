Iteration is often implicit since all functions are automatically [[broadcast]]ed on [[list]]s and pair values:

```wasp
square number=number*number
square [1 2 3] == [1 4 9]

square [a:1 b:2 c:3] == [a:1 b:4 c:9]
```

Bare multi-arg application (`square 1 2 3`) is **not yet** broadcasting — pass a list: `square [1 2 3]`.

```text
# not yet: shell / path broadcasting
delete file = run `rm $file.name`
delete files in ls /
```

The [[all]] keyword takes a [[block]] on the left or right making it a [[functor]] similar to [[map]]:
`delete all files`
`all files {delete it}`
`all processes start` // here start is un[[charged]] code, identical to
`all processes {it.start}`

[[math]]ematical signature:

```text
 all :: block `all` iteratable  | `all` iteratable block
 each :: action `each` iteratable  | `each` iteratable action 
```

Todo: what if the block retuns an iteratable? [[Ambiguity]]?

Again [[broadcasting]] should make the `all` keyword superfluous in many situations. `print characters in "hello"` runs today; prefix `all` does **not yet**:

```wasp
print characters in "hello"
```

```text
# not yet: all as a functor keyword in this position
print all characters in "hello"
```

Other Iteration see [[for]] keyword:

```
for 1..10 : print it 
for chars in text: print it
for friend in [foe1, friend1, foe2, friend2]: print it 
```

Interesting: [[string]] Iteration Interesting: (structurally) [[matching]] for [[condition]]

Here we see overlap with the `that` keyword (**not yet** in warp — worked in the python [[Angle]] implementation):

```text
nums=[1,2,3,4]
print nums that are even
```

The keywords, functions or functors `each` `any`  and `all` are reserved. On lists, `each` / `all` as `for`-like forms run today; English set filters do **not yet**:

```wasp
each [1,2,3]: print it
all [1,2,3]: print it
```

```text
# not yet: `all numbers > 2` as a filtered iteration
all numbers > 2: print it
```

The last example may seem difficult, but it is just the `>` operator acting on the whole set via [[broadcasting]]

[[Question]] when and why would `for` `for each` `for any` and `for all` ever differ?

open [[questions]]
