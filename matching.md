Angle has different types of matching

### type matching

see [[type inference]]

### Match by type name:

Merge the concept of type and variable (name) in simple functions:

```warp
class contact{name:text; image:text}
to assign a photo to a contact: contact.image = photo
c = contact("Ann", "")
assign "me.png" to c
c.image   // me.png
```

Here both photo and contact act as matching types and as variable identifiers. What sounds pretty complicated is very
obvious in code (see above).

Fibonacci in Angle is

```warp
fibonacci number = if number<2 : number else fibonacci(number - 1) + fibonacci(number - 2)
fibonacci 10   // 55
```

Note how [[number]] simulataneously acts as [[type]] and [[variable]] name. This [[invention]] is called [[matching]] by
type name. Note how the unique [[argument]] `number` can be accessed via `it` keyword and brackets are optional

[Auto typed](type-inference) fibonacci in Angle is

```warp
fib := if it<2 : it else fib(it-1) + fib(it-2)
fib 10   // 55
```

### The rule

A phrase head splits into parameters at its prepositions (`to of from with in into at by for on`). In each part the
last word names the parameter and the words before it are its type:

```warp
to plus number a to number b: a+b
plus(1.5, 2)   // 3.5
```

- Without a written type, the name is matched as a type: a known type (`int`, `number`, a plural, a declared class)
  types it; an unknown noun is just an untyped name (`to measure a parcel: parcel+1`).
- A name of several words is typed by its last word (`to call a phone number: number+1` takes a number), unless the
  words name a declared class (`class full name {…}`).
- A lone type word is also `it`: `foo of int = it + it; foo 3` is 6.
- An article (`a an the`) followed by a type word is an article: `to square a number: …` names the parameter
  `number`, not `a`. Standing alone it is a name: `to add a to b: a+b`.
- Two definitions that differ only by unknown nouns are an error that asks for the classes: `to kill a person: 1;
  to kill a dog: 2` says "kill is defined twice; declare class person and class dog to dispatch on them".

A typical [[class]] [[record]] with [[optional]] fields can be expressed like this

```
class contact {
 name 
 email?
 phone?
 address {
  street
  city
  zip?
 }
}
```

Again we have the concept of [[matching]] by type name: The field email is inferred to have type Email

Usually if fields of the same type occur more than once there are natural distinguishing aspects (*planned*, card multi-word-fields):

```text
class full name{
    first name
    last name
}
```

However in some situations one may chose to disconnect the variable name from its [[type]]:

```
class foo{
    bar name
    buz name
    box name
}
```

Todo: In case of future multi-word class names without hyphones: How to avoid undesired matching of class names from different contexts.

## switch pattern matching

To match a [[list]] of items against criteria, we could adopt the beautiful [[Rust]] syntax:

[[https://doc.rust-lang.org/std/keyword.match.html]]

```rust
fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => 1,
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter => 25,
    }
}
```

In warp:

```warp
enum Coin { Penny, Nickel, Dime, Quarter }
to get value of coin in cents:
    match coin {
        Penny : 1
        Nickel : 5
        Dime : 10
        Quarter : 25
    }
cents = get value of Dime in cents
cents   // 10
```

`switch` is a synonym of `match`. Keys made of values, alternatives, ranges and types: [[switch]]; lists, tuples, maps
and enum cases with values: [[pattern-matching]].


Other pattern matching implementations:
[C#](https://www.thomasclaudiushuber.com/2021/02/25/c-9-0-pattern-matching-in-switch-expressions/)
[ugly java](https://docs.oracle.com/en/java/javase/17/language/pattern-matching-switch-expressions-and-statements.html)
[swift](https://www.swiftbysundell.com/articles/pattern-matching-in-swift/)
[grain](https://grain-lang.org/docs/guide/pattern_matching)
[rust](https://doc.rust-lang.org/book/ch18-00-patterns.html)


# variant matching
[[enum]]s aka [[variant]]s are aliases which are only needed for interop, otherwise all node_pointer are prone
to [[matching]]
