[[enum]]s aka [[variant]]s are aliases which are only needed for interop, otherwise all node_pointer are prone
to [[matching]]

# enum

An enum names its cases. Each case is its own value, of the enum's type:

```warp
enum Coin { Penny, Nickel, Dime }
Coin.Dime      // Dime
Dime is Coin   // yes
```

`Coin::Dime` and Swift's `.dime` name the case too.

A bare case name means the case where nothing else of that name is around, or where its enum is expected. Beside a
class of the same name, the bare name is the class:

```warp
class Box { n: int }
enum Kind { Box, Other }
Box(3)          // the class
k: Kind = Box   // the case: a Kind is expected
Kind.Box        // the case
Other           // the case: nothing else is named Other
```

## Cases and numbers

A case is not an int. It becomes one only when you ask, and you say how to count:

```warp
Coin.Dime as index      // 2, counting from 0, as C does
Coin.Dime as position   // 3, counting from 1, as # does
```

An index and a position are the two kinds of [[indexing]] counts: `xs[Coin.Dime as index]` and
`xs#(Coin.Dime as position)` find the same item. For C, a plain `as int` gives the index.

The other way round, an int is an index (*Planned:* card enum-from-int):

```warp planned
2 as Coin   // Dime
Coin(2)     // Dime
9 as Coin   // error: 9 is no Coin case
```

An int is never a case on its own. Calling `f(c: Coin)` with `f(1)` is a type error, and its fix offers
`f(1 as Coin)`.

## Cases with spellings

A case can carry a text, its raw value as in Swift or TypeScript. It converts to that text and back, and
equals it:

```warp
enum Level { Error = "error", Warning = "warning", Hint }
Level.Warning as text      // "warning"
"error" as Level           // Error
Level.Error == "error"     // yes
Level.Hint as text         // "Hint": a case without a spelling is spelled by its name
```

A case can carry a number instead, as in Swift: `as int` gives it and `as Coin` takes it back; a case without one
counts on from the case before it (the first from 0). `as index` and `as position` still count the cases.

```warp
enum Coin { Penny = 1, Nickel = 5, Dime = 10 }
Coin.Dime as int      // 10
5 as Coin             // Nickel
```

## Matching

A match on an enum must name every case, or end with `other`:

```warp
cents(c: Coin) := match c { Penny: 1; Nickel: 5; Dime: 10 }
```

Leaving out `Dime` is the compile error "match on Coin misses Dime".

## Cases with values

When one case carries values, the enum is a tagged union, see [[variant]]: `enum Shape { Circle(r), Dot }`.

On hold: written values, C's `enum Coin { Penny = 1, Dime = 10 }`. WebAssembly's WIT enums carry no values,
so a case is known by its name and its place only; an FFI that needs C's numbers works around it.

A plain case is its own value: `Coin.Dime as int` is its position (2), `2 as Coin` is Dime. A spelled case
`enum W { A = "a·b", B }` reads `W.A as text` "a·b"; an unspelled case is spelled by its name (`W.B as text` "B").
