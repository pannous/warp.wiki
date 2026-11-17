A pattern is a specification of a [[node]] structure, which matches just by its layout, without any inheritance.

The core data type [[node]] enables all kinds of data, but sometimes we want to hold more restrictions 

All other internal elusive types are constructed from these base nodes :
```
pattern Pair = Key(key, Op.Colon, value) // all syntactic `a:b` shall be parsed as this specific key-value pair
pattern If = (·if condition then_block else_block) // code with holes via `List`
```

It's mostly used internally for the compiler, but can also be applied as some kind of [[macro]] system.

# class vs pattern

## class
A type, in the class or nominal sense:

A value is made as that type: Call(f, args) produces a value tagged Call, and it stays a Call forever.
Membership is declared once, at creation. Checking it is just reading the tag.
One value has exactly one class.
It needs somewhere to hold the tag and the fields, which is why it usually becomes a struct.

## pattern
A pattern, in the structural or view sense:

Nothing is tagged. A pattern is a test, a way to take the value apart and a way to build it, over a representation that already exists: here, a plain Node.
Membership is observed: a Node is an If if it looks like (·if c a b), no matter who built it. The reader, a rule or a quote all count.
One value can match several patterns at once, for example If and also “any round list”.
It adds no storage. So everything the Node already carries comes along for free: metadata and positions, printing as code, quoting and splicing, warp format.

# strength
* **One kind of value, from the reader to the kernel.** [[rule]]s and rewrites take a Node and give a Node: one walker, one printer, one equality, one serializer for every stage. Nothing is converted into objects and back, and no visitor class per node kind repeats the same tree walk.
* **No classes inheriting from Node.** Node is a closed [[enum]] of a few variants, not a class hierarchy: a class `Call` would not be a kind of Node but a second, separate kind of tree. What we mean by "a Call" is "a Node of this shape", and that is exactly a pattern.
* **Positions for free.** A Node's [[meta]] data rides along through every rewrite: a node a rule builds takes the position of the node it replaced, so errors point at the user's line. A class instance has no meta data and would need an `origin` field in every class.
* **What classes would give, patterns give too:** named fields (`node.condition`), types (typed holes, `condition: Node`), and a closed union `kernel = If | Call | …` the compiler checks for completeness.

Where they meet: a pattern can still be used as a type: f(n: If), or if n is If with the type narrowed after that check. That’s a refinement type, “a Node where this shape holds”. So patterns aren’t “not types”; they are types defined by shape over an existing type, rather than new kinds of values.