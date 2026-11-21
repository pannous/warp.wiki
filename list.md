`(1 2 3) {1 2 3} [1 2 3]` all denote a list with 3 elements.
`{a:1 b:2 c:3} [a:1 b:2 c:3] (a:1 b:2 c:3)` all denote a [[map]] with 3 elements.

The fundamental data type of lisp is a list,   
The fundamental data type of wasp is a [[node]]:

A node can express different forms of [[data]], it contains a list of other node_pointer, which might be [[key]]
-[[value]]-[[pair]]s, naturally forming [[map]]s which can be evaluated as [[block]]s.

lists can have different grouping symbols:  
separators ',' ';' '\n' '\t' ' ' and  
enclosures '()' '[]' '{}'.

These different enclosures have slightly different semantics:  
* () [[group]]s are used for [[tuples]]
* {} [[object]]s are used for [[blocks]]
* [] [[pattern]]s are used for [[matching]] and [[indexing]]

However, Without special context, all combinations of enclosures and groupings are identical denotations for lists:
```text
a={1 2 3}
b=[x,y,z]
c=("u";"v";"w")
d=1,2,3   // asks: one list or three statements? (bracket it: [1,2,3])
e=(1;2;3)
f={
 x=1
 y=2
 z=3
}// functions as lists of statements/expression separated by '\n' are still a kind of list
```

* square braces can have special semantics as [[pattern]]s 
* curly braces can have special semantics as [[closure]]s / [[code]]

[[Todo]]: Different separators have different bindings: While 1,2,3 binds as one expression, 1;2;3 yields the last element as return value.

As such, cvs and tsv files are valid [[data]] in [[wasp]].
Lists with different enclosures and groupings can be nested to form 
higher order [[array]]s, [[map]]s, [matrices](matrix), [[tensor]]s etc:
`m=(1 2; 3 4)`

# custom enclosures
Utf has a variety of enclosures, Warp supports them out of the box. 
```text
# not yet / partial: many Unicode enclosures still fail under warp eval (e.g. ﴾ ﴿) (card unicode-enclosures)
() ﴾ ﴿ ﹙﹚（ ） ⁽ ⁾  ⸨ ⸩
{} ﹛﹜｛｝    ﹝﹞〔〕〘〙  
[] 〚〛〖〗【】『』「」｢｣ ⁅⁆
«» 《》〈〉〈〉
︷ ︵ ﹁ ﹃ ︹ ︻ ︽
︸ ︶ ﹂ ﹄ ︺ ︼ ︾
```
By default these act just like common [[group]]s however custom circumflex operator overloading is planned.

also see ‖…‖ norm, floor and ceiling operators 

# mathematical vectors

within curly braces `{}` all groupings act as column forming!
otherwise ' ' and ',' act as row forming, whilst ';' and '\n' act as column forming!

```warp
x=(1 2)
y={3 4}
x*y   // 11, 1*3+2*4
```

All functions automatically consume lists via auto [[broadcasting]]:
```wasp
square:=it*it
square([1 2 3]) == [1 4 9]
```
`square [1 2 3] == [1 4 9]` reads two ways for an untyped parameter (decision refuse-never-guess): the compiler asks for the parentheses.

Bare `square 1 2 3` still errors (arity); broadcasting needs a list argument — see [[broadcasting]].

lists have outer operators, inner operators and element wise operators:
*Planned:* the inner `\+` and outer `/+` operators (card inner-outer-operators):
```text
x={1 2}
x x = (1 2; 1 2) // outer concatenation
x + x = (1 2 1 2)  // list concatenation
x .+ x = (2 4)  // element wise addition
x \+ x = (2 4)  // inner addition
x /+ x = (2 3; 3 4) // outer addition
```

### Appending
`+` and `+=` append an item that is no list; a list is concatenated. `t = []` starts a list:
```warp
xs = [1 2 3]
xs + 4      // [1 2 3 4]
xs += [5 6] // xs grows in place: [1 2 3 5 6]
t = []
t += "a"    // ["a"]
```
`t = ø; t += "a"` fails: start a text with `t = ""`, a list with `t = []`.



The following is typical data with implicit lists in [[wasp]]:
```wasp
v=[1,2,3]
m=(1 2 3, 4 5 6)
t=(1 2, 3 4; 5 6, 7 8)
```

Spaced values are a list: `v=1 2 3` is `[1 2 3]`, and so is a line of its own like `2⁻¹ 2⁰ 2¹` or `1+1 2+2`.
A sign glued to a later value still asks: `v = 5 -2` could be the list `[5 -2]` or `5 - 2` (write `[5 -2]` or `5 - 2`).
Unbracketed `v=1,2,3` asks whether it is a list or separate statements; use `v=[1,2,3]`.

Because space, comma, semicolon and Newline have decreasing [[binding]], they can be used to form arrays, matrices,
tensors of three, four or higher dimension.

From tightest to loosest the separators are: no blank (a glued run), blank, `,`, `;`, tab, newline. A tab between two
items of one line separates columns; anywhere else it is a blank. A `;` at the end of a line is a newline. Inside
brackets the list takes the loosest separator used in them, and a list of one item is the item itself: `(c)` stays one
group, `(1 2; 3 4)` is a 2×2 matrix.

The fundamental data type of lisp is a list,  
The fundamental data type of wasp is a [[node]]  
which contains a list of other node_pointer, a [[value]] and or a 'next' node which might form  [[key]]-[[value]]
-[[pair]]s, naturally forming [[map]]s which can be evaluated as [[block]]s:
```
{a b:c d{e f g}}
```

When space, comma, semicolon or newline are used purely unmixed inside list brackets or in data, their usage is equivalent, all forming the same list:`[1 2 3] == [1,2,3] == [1;2;3]`.
`;` and newline bind loosest. A block literal is a value: `{1;2;3}`, `(1;2;3)` and `[1;2;3]` all keep every item and evaluate to the list `1 2 3`, `{a:1⏎b:2}` stays an object with both keys. Running a block (the program root, a function body, an `if`/`while` branch) evaluates its items in order and yields the last one: the program `1;2;3` evaluates to `3`, `'hello';(1 2 3 4);10` evaluates to `10`, `f:={1;2;3};f()` evaluates to `3`. Space and comma bind tighter and always form value lists; `(1 2, 3 4; 5 6, 7 8)` is a tensor.
In context however their semantics vary (as seen above in case of the tensor, or ubiquitously in programming code blocks). Comma and space bind more closely than assignment so that a=1,2,3 can be written without braces.

Inside a list without commas, a space before a glued sign starts a new item, whatever stands before it:

```warp
a = 5
[a -1]   // [5 -1]
[a - 1]  // [4]
```

`[a-1]` and `[a - 1]` subtract; outside brackets `x -1` subtracts too.

All functions can be fed with lists because of auto broadcasting: If a method does not have a signature which takes explicit lists, each parameter will get applied individually:
square(1,2,3)==1 4 9

Todo: maybe add compiler warning for [] lists:  
"patterns [] have special semantics in wasp and should be avoided as lists. Use () for lists instead"

# Tuples
A tuple is a [[list]] with fixed length and fixed size.
A named tuple is a map with fixed keys, length and size.

Because of these properties addition of tuples is element wise:
( 1 2 3 ) + ( 4 5 6 ) == (5 7 9)

This is an important distinction to object lists where 
{1 2 3 } + { 4 5 6 } == {1 2 3 4 5 6 } 

Unlike in some other languages, tuples in Warp can be both mutable and immutable (constant final).

To be safe Warp has explicit element wise operations .+ etc

Todo: can the ++ operator be overloaded for tuple concatenation ? Conflicts with element wise increase

# Arrays and Vectors
In warp a list holds any elements, numbers unboxed, so there is no separate vector type: a list of ints is `ints`
or `list of int`. Ported `Vec<int>`, `vector<int>`, `Array<int>` and `ArrayList<int>` read as that list, with the note
"warp says list".

The list words are there without `use`, as a method or a function alike: `[3 1 1 2].unique()` and
`unique([3 1 1 2])` are both `[3 1 2]`.

Arrays are lists of fixed type and possibly predefined length.
Vectors are (numerical) lists of fixed length and fixed type.

```
x:int[10]
y:char[20]
z:person[]
```

Note that in Warp, [[char]] is shorthand for utf-8 character ( [[codepoint]] )

Internal note: Warp arrays are allocated in wasm linear memory, thus on 'heap' so to speak.

## Spread

A spread splices a list into a list literal, written `...xs` as in JavaScript or `*xs` as in Python:

```warp
xs = [1 2]
[...xs, 4]    // [1 2 4]
[0, *xs]      // [0 1 2]
```

## Python's words

`a = []` and `b = {}` start empty, and Python's list and dict words work as aliases: `xs.pop(i)`, `xs.clear()`,
`xs.extend(ys)`, `reversed(xs)`, `tuple(xs)`, `m.pop(k)`, `m.items()`, `m.update(n)`, `m.setdefault(k, d)`,
`dict.fromkeys(ks, v)`. `xs.index(x)` counts from 0 as in Python; warp's own `xs.index_of(x)` is the position, from 1.
Built-in types convert as calls: `hex(255)` is 0xff, `byte(65)` 0x41, `decimal(1/6)` 0.16̅.

# Typed lists
Lists of objects are denoted by semantic plural 's':
```
person{
    numbers
    addresses
}
```
means class person has an array of type number and and array of type address as [[field]]

equivalent syntax (*planned:* `x = number[]` as an empty list and `list of numbers`, card list-type-forms):
```text
numbers x  // Warp style
number[] x  // c style
x : [number]  // Swift style
x = number[]
x is list of number
x is list of numbers
```

[[danger]] : 
`numbers x,y,z` means x,y,z are each of type number (not each a list)!

### Internal representation
Typed arrays have Node kind `Type::arrays` and any Node [[type]].

Untyped arrays and typed vectors are represented via Node kind:
```cpp
enum Type {
    // each class can be made into a typed list / vector int => int[] :
    classe, // as Java class,  primitive int vs Node(kind==int) == boxed IntegerType.
    vectors, // any[] vs Node[]  list of type class!  e.g.  numbers xs => xs.type=number(type=vectors)
    arrays, // Node[] vs any[]  untyped array of Nodes. Unlike vector the node is NOT a class!
}
```


# List initialization
As Warp is both a high level and low level programming language, it allows abstract arrays and construction of memory bound arrays:
```wasp
person{
    numbers
    addresses
}
```

```text
# not yet: bare field names next to a fixed-length typed field (card bare-field-names)
person{
    numbers
    addresses
    id:int[8]
}
```

Speakable syntax for list initialization:
```text
# not yet: speakable fixed-length list init (card list-type-forms)
    id of 8 numbers
    id is 8 numbers
    id as 8 numbers
```

`[]` stays a list: `print []` shows `[]`, `type([])` is list, and it still equals ø.

## Growing, filtering, sharing

- `size`, `count` and `#` count items (`len(x)` works, with the hint `#x`); bytes are `byte_size`.
- A list does not grow past its end: `xs[5] = 2` on a one-item list throws a catchable `index out of range`.
- `xs + item` and `xs += 3` append an item that is no list; a list on the right concatenates, `[1, 2] + [4]`.
  `.+` adds element-wise; `3 times [1]` repeats (`[x] * n` is refused).
- Spaced values are a list: `xs = 1 2 3` has three items.
- `xs where it > 1` filters; `xs.pop()` gives the last item.
- `xs.each.count` reads a field of every item: `sum(counters.each.count)`.
- Lists and maps are shared like instances: after `n = m; n.a = 2`, m.a is 2; `x.copy()` copies.
- `.x .y .z .w` and their combinations read a list of 2–4 numbers (`v.zyx`); its Euclidean length is `norm(v)`,
  `length` stays the count.
- A pair reads as two items: `p = (a: 1)` has `#p` 2, `p#1` a, `p#2` 1. A range holds only its ends; `1 to 4`
  includes 4, `1..4` does not (see [[range]]).
- `2 in xs` is yes or no; `count(2 in xs)` is refused with the did-you-mean `xs.count(2)`.
- `all xs in t`, `xs are in t` and `are xs in t`: every item of xs is in t; `any xs in t`: some item is.
- `xs.add(2)` appends; round brackets are a plain list too: `a = (1, 2, 3); a#1 = 9` gives [9, 2, 3].
