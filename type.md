The concepts [[class]] and type are synonymous and represent prototypic [[schema]]tics of data.

[[code]] and [[data]] in [[angle]] is a tree of [[node]]s.
A node has a [[type]], which is itself a node (object/class), 
not to be confused with the [[kind]] of a node which are primitive internal type enums used in serialization.

# Types

Types in angle can be added to [[variable]]s  with these [[syntax]]es:
```
i is 7 as integer
i as integer is 7 
integer i=7
i:integer=7
```
The `as` keyword eventually adds a cast to the guaranteed type.

The `as` keyword also denotes [[return]] types of functions, which is no coincidence:
philosophically [[charged]] variables are just [[closure]]s without parameters.

# typed arrays

[[list]]s in angle can be typed with these [[syntax]]es:

```
letters : chars
letters = chars
letters = char[]
letters = [char]
```

## fixed length typed lists

```wasp
upcases = 26 * char
letters = char[3]
```

```text
# not yet: `N * person` needs a defined person type/value that multiplies like char
friends = 3 * person
```

# typed arguments
[[argument]]s have an additional syntax in which the type and the variable name conincides 

```
fibonacci number = if number<2 : number else fibonacci(number - 1) + fibonacci it - 2
```

Types can have [[alias]]es and [[cast]] operators to keep the forest of types clean.

Note how [[number]] simulataneously acts as [[type]] and [[variable]] name.  
This is called [[matching]] by type name.

When scripting or writing small projects, developers may chose to omit types thanks to [[type-inference]].
Otherwise adding types is encouraged, though never obligatory:
```
fib of int = if it<2 : it else fib(it - 1) + fib it - 2
```

An omitted type and `any` are not the same: `f(x)` asks the compiler to infer the type and build a fitting version,
`f(x: any)` takes every value boxed (as a [[node]]) and decides at run time. See [[function]] "Untyped and `any`
parameters".

# Custom types
    type Human = {
      name: string;
      age: number;
    }

## Optional types and optional values

### Optional types
Angle is an optionally typed language meaning types are allowed but not strictly required.
Types on variables and parameters are encouraged and often helpful for the compiler and humans, but mostly optional due to [[type inference]].
### optional values
Even though sounding similar, optional types and [[optional]] values are different concepts:
Optional values means that the developer can express the fact that a value may be absent or on the other hand: [[required]].

Example:
```
 contact {
    name required,
    phone number,
    email optional
  }
```
Here the field name must always have a provided value, but the type of name is not specified, inferred to be Name
by [[type matching]], which is compatible to [[String]], as all node_pointer in angle.

Here phone number on the other hand has a provided type of Number (through syntax and inference rules) but the field is
not marked as required, making it semi optimal by default.

Here email has inferred type Email but optional values:  
It can be [[absent]] or [[missing]] or [[empty]], which is internally expressed by different kinds of typed [[null]]:  
A [[missing]] person can never be handed to a function which expects numbers.

### Unions

`or` (or `|`) joins types: the place takes a value of either, and refuses others:

```warp
s: int or text = 3     // fine, as is "three"
p: int | text = [1]    // error: a list is no int or text
```

Unions work for variables, fields, parameters and result types (`def f(x) as int or text {…}`), and with classes:
`s: Circle or Square`. `x is (int or text)` tests one.

A union can also type the first parameter of a function. A following comparison applies to the function's result:

```warp
is! 'f(v: int or text) := v; [f(2), f("a")]' [2, "a"]
is! 'f(x: int or text) := if x is int then x else 0; f 2 < 3' true
```

`type` reports the inferred element type of a list when one is known:

```warp
is! 'type([1/2, 3/4])' 'list of rational'
```

### Empty fields

A field holds ø only when its type says so with `?`. A class whose field needs its own class can never be built:

```warp
class Tree{left: Tree?; v:int}   // left may be ø
class Node{next: Node; v:int}    // error: next can never be filled; fix: next: Node?
```

### type declarations
Similar to c# 10 namespaces, per file classes can be declared as declarations to get rid of unnecessary indentation:
```
namespace test; //applies to the whole file
class Foo; //applies to the whole file
int bar (){ 42 }
// …
int boom (){ -1 } // declares test.Foo.boom
```

IDE support to display the current context is desirable

By the way an [[alias]] for class is type, and for namespace is [[context]]

## internal and user types

Angle and wasp have internal types which should mostly be isolated from users,  
as well as exposed types which should be the ones used by developers:

### user types

* [[number]]
* [[string]]
* [[any]] object, implicit default type 
* [[list]]s and [[map]]s often don't need their type exposed: `x=[1 2 3];y={a:1 b:2 c:3}`  

Having [[list]]s and [[map]]s as universal builtin types with no explicit type may come as surprise, but this is one of them main premises if not [[inventions]] of wasp.

How can any, list and map be the default type at the same time?  
Any node can have arbitrary children and thus act as a list.
Any node can have arbitrary properties and thus act as a map.
Any list can contain pairs and thus act as a map.
In fact map are just lists of pairs under the hood.


While every node is any node, there are specializations:

### Internal types

A node has these different **internal primitive** types(kinds),  
all aligning to 64 bits in the form of [[smart pointer]]s:

* [[nil]]s : Null types
* [[object]]s : {…} [[block]] [[data]]  with children denoted by {}, closures
* [[group]]s : (…) meta params parameter attributes lists denoted by ()
* [[pattern]]s : […] selectors matches, annotations! [public export extern] function mul(x,y){x*y}
* [[string]]s
* [[long]]s : also for storing ints and bools 
* [[real]]s : for storing floats and doubles
* [[pointer]]s : internal wasm [[pointer]]

Adding children to primitive types is allowed yet usually discouraged.
Since mostly primitive are held by [[reference]]s (in [[variable]] [[pair]]s), this is a non-issue as
properties can be added to references freely:
*Planned:* meta on plain values (card meta-on-values).
```text
x=4
x.even=true // meta information
```  
This will internally be represented as (psydocode:)

```text
# pseudocode (not runnable): internal node shape
{node name="x" value=4 kind=long children=[{even=true}]}
```

[[NodeTypes.h]] and [[NodeValues.h]]
To avoid name clashing, all type names end with s:

# Internal types

There are three types of type in Angle:
wasm types  (i32u etc)
wasp types  ([[kind]] of [[node]]) number, strings etc primitives angle types (classes of [[node]] [[object]]s) Date,
Time, etc

# Classes

When speaking of type in the context of Angle one usually refers to the last type of type, as they are the only ones
that can be user defined:

```
class person{name, email?, address{street,city?}}
```

## Callable instances

An instance with a `call` method can be called like a function. The method receives the instance and the arguments:

```warp
is! 'class A { k: int; call(x) := x + k }; a = A(1); [a(2), A(10)(2)]' [3, 12]
```

A separately defined `call(a: A, x)` also works; a value can be passed to the instance with `x |> a`.

# Algebraic datatypes

While classes are product types, enums and unions are classical sum types. This concept is extended in languages like [[rust]]:

type WebData
        = NoRequest
        | Loading
        | Failure HttpError
        | Success MyData
        
Which allows for great safe pattern matching     

Advanced algebraic types would be
* Finite limits: a generalisation of finite products (i.e. the ADT product type), where we additionally require intersection types.
* Finite colimits: generalisation of finite sums (i.e. the ADT union type), where we additionally require quotient types 

Functions are exponential types

 (A^B)^C = A^(B*C):
   (f) => (b, c) => f(c)(b)
   (f) => c => b => f(b, c)

Obviously not part of the MVP angle implementation

# Records and equality

By default all [[data]] and all classes in Angle that dont define their own [[equality]] [[method]] are records:
Records are distinct from classes in that record types use value-based equality. Two variables of a record type are
equal if the record type definitions are identical, and if for every field, the values in both records are equal. For
data the equality comparison descends into children with other children, but value focussed: a:{x=3.0} and b:{x=3} are
equal, because the root name is considered the variable name and the fields x=3.0 and x=3 are [[compatible]].

# Functions, methods, properties

Record types in Angle are the same as other class types, as all methods live outside classes, just like in [[julia]],
via multi-[[dispatch]]:

```wasp
class person{}
class dog{}
to kill a person { "BYE!" }
to kill a dog { "WUF!" }
```

(`tell him` / `tell it` English forms are separate; the dispatch needs declared classes.)

The register for functions including their [[properties]] exists separately in memory.

## Internal [[value]] kind

The internal value [[type]] known as node “kind” corresponds losely with the node “type” which is a pointer to another
node.  
Example pseudocode:

```text
# pseudocode (not runnable): internal value kind vs type pointer
node{
    value.longy=1
    kind=longs,
    type=BoolType
}
node{
    value.longy=1
    kind=longs,
    type=Integer
}
```

Hereby [[enum]]s and other complex data with the same primitive value can still be differentiated unless the emitted
wasm is optimized.

### Typed [[list]]s / arrays
Internal representation 
Typed arrays have Node kind `Type::arrays` and any Node type.

### Todo `in` and as operators for typing
Usually the "[[in]]" operator checks the existence in lists.
Usually the "[[as]]" operator casts to a different type.
Todo: can they have a double function as such: ?
```text
# not yet: `in` / `as` as field typing (same as [[field]])
person{
    age in years
    name as string
}
```

### Representation

In object space types are just references to [[Node]] of internal Type enum in Rust (NodeTypes.h class in C++).

A variable's type joins every value written to it: a variable given kinds that do not mix (`x = [1]; x = 5`) is a
compile error, while an int widening to a float is fine and a list without a declared type stays a list of any.
`type(ø)` is `class empty`. A parameter typed `a or b` holds what the members share: `f(x: int or text)` takes
"a" and refuses `[1]` at compile time.

## Foreign type names and generic letters

Kotlin and Java type names (Int, Long, Double, Float, String, Boolean, Char) are aliases of int, float, text, bool and
codepoint, with a hint naming the warp word; a program's own `class Int` shadows them. A declared alias wins over the
one-letter generic reading: after `type T = int`, `f(x: T)` takes ints. `n is Key(h, Op.Define, b)` matches a node
case and binds its parts.
