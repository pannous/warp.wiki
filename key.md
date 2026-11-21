# key

In Wasp, a key is a node with another node as its [[value]].
```
a:1
b:"Hello"
c:fibonacci
d:fibonacci(10)
e: x+1
person:{name:James, age:45}
```

The person example shows how key value [[pair]]s form natural nested [[data]]: [[map]]s and [[tree]]s.

The difference to ```person{name:James, age:45}``` is, that here person contains name:James and age:45 as [[child]]ren.
In ```person:{name:James, age:45}``` person contains {name:James, age:45} as value.
`{name:James, age:45}` itself is an unnamed object with children name:James and age:45.

Internally these slightly different representations may be normed and [[flat]]tened at times.

Semantically `person:{name:James, age:45}` is passive [[data]] whereas `person{name:James, age:45}` denotes an active constructor of person if available, otherwise passive data too.

How `:` reads depends on the blanks around it:

- glued on both sides it binds tightly: `a b:c d` is `a (b:c) d`, and in a glued run `:` splits the run, `a-b:2` is
  `(a-b): 2`;
- glued left and a blank after it, it takes the rest of the phrase up to the next separator: `a: b c d` is
  `a: (b c d)`, and in `{a: 1, b: 2}` the comma ends each value;
- a blank on both sides takes everything before it as the key: `a b : c` is `(a b): c`;
- a blank before and none after is no key, `a :b` stays a word-and-symbol phrase;
- at the end of a line, an indented block after it is the value.

`=` and `:=` split a phrase before the `:` of a declaration: `x: int = 3` is `(x: int) = 3`, `f(x): int := x` is
`(f(x): int) := x`. A head glued to a bracket group is a different key from a colon one: `a{x:1}` is a constructor
call, `a:{x:1}` is data.

# complex keys

In Wasp, keys need not be primitive values, but can be complex objects:
```(a b c):(d e f)```

This is represented internally by having the left side as [[children]] and the right side as [[value]]
⚠️ In complex keys, children represent the key object, not the [[value]]!

# empty values
The [[value]] of a key can never be [[null]], but it can [[unknown]]:
Either as a [[reference]] to a node of type [[unknown]], or by pointing to [[null]].
Such keys can still have a [[type]].

Unlike other languages, a key in Wasp contains it's value itself.

In Wasp, a key is a node of internal kind Type::key.