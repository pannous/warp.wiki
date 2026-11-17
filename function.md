Functions can be defined in the following natural ways:
```
function square (n: number){ n*n }
to square a number: return it * it
square of a number = it * it
square(number n)=n*n
square(n)=n*n
square:=it*it
```
The parser should differentiate between [[variable]]s and functions via these heuristics:
1. functions have braces left of the assignment `square(n)=n*n` or
2. functions have blocks right of the assignment `square = {it*it}` or
3. functions use `:=` for the assignment `square:=it*it`

The difference to `square=it*it` is that variables get evaluated instantly and only once, whereas
The function `square:=it*it` is a dangling [[closure]]

Under the hood all are represented equally: as the [[charged]] [[data]]
```
square = {it*it}
```
Together with an entry in the [[pattern]] dictionary
[:square, number] => &square denoting that the symbol 'square' together with the type number should be [[resolve]]d to
the function square.

Functions are unary prefix [[operators]], that is in an expression
` a f b c ` they get parsed as ` a (f (b c)) `

An argument reaches right while it still fits the parameter: `sqrt 4 + 5` is `sqrt(9)`, but `count xs > 3` is
`(count xs) > 3`, since a comparison is no list; `neg 1 > 3` of `neg(b: bool)` takes the whole comparison.

Every function generates a suffix operator:
square 2 == 2 squared

The suffix word is the function name plus `d` or `ed` (`squared`, `sorted`) for any function taking an argument.
An ungrouped mix with arithmetic, `1+2 squared`, is ambiguous: the compiler asks whether it means `1+(2 squared)` or
`(1+2) squared` (user, 2026-10-03); unanswered it is an error naming both forms. `2 squared+1` is `(2 squared)+1`.

## Untyped and `any` parameters
Two ways to leave a parameter open, with different meanings:
- `f(x)`, **untyped**: "work it out for me". The compiler infers x's type from the body and the calls, and builds a
  fitting version: `f(x) := x * 2` is a numeric function for `f(3)` and a text repeat for `f("ab")`.
- `f(x: any)`: "I take everything, decided at run time". One dynamic version for every value; x is held boxed, as a
  [[node]] (`f(x: any)` is `f(x: node)`), and nothing is inferred.
```warp
f(x) := x * 2; f(3)                                         // 6
f(x) := x * 2; f("ab")                                      // "abab"
describe(x: any) := type(x); [describe(3), describe([1])]   // [class nat, class list of int]
```
Not yet: one untyped function called with different types in the same program gets one version per kind
(card untyped-param-inference); today it is inferred once.

For clashes between libraries both count as untyped: neither says what the function is about, so overloading can't
keep two modules' versions apart. A library word without a parameter type or a return type is private to its module
unless marked `export` (decision library-word-visibility).

## Partial application

A `_` leaves an argument open and makes a new function:

```warp
add(a, b) := a + b
inc := add(1, _)
inc 5   // 6
```

Each `_` is a parameter, in order: `sub(_, 1, _)` is `(a, b) => sub(a, 1, b)`.

Without the hole, `inc := add 1` is an error that names the fix: "add needs 2 arguments, inc := add 1 leaves some
out … fix: inc := add(1, _)". `twice := double_it` names a
function under a second name, as `twice = &double_it` does.

## Methods

A function taking a class as its first argument is a method of that class. There is no separate method syntax to learn:
`x.f(a)` is just another way to write `f(x, a)`.
```
class Deck { cards:int }
sort(d:Deck) := "shuffled " + d.cards + " cards"
sort(Deck(52))      # shuffled 52 cards
Deck(3).sort()      # the same call
```

As `f x` is `f(x)`, a method call needs no parentheses either: `xs.insert 4` is `xs.insert(4)`.

A definition for a class adds a method to the function, it never replaces it: `sort` still sorts lists.
```
[3, 1, 2].sort()    # [1 2 3]
```

A method written inside the class body is the same thing, with `self` and the fields at hand:
```
class Deck { cards:int; take(k) := cards - k }
Deck(5).take(2) == take(Deck(5), 2)
```

In a method a bare field name reads and writes the field, in the class body as outside; `let` makes a local of that
name instead, which hides the field from there on:
```
class Deck { cards:int }
deal(d:Deck) := { cards = cards - 1; let cards = 99; cards }
d = Deck(5); deal(d) + d.cards   # 99 + 4
```

The most specific method wins: a class's own method beats its parent's, a typed one beats an untyped definition.
```
class Animal { name }
class Dog extends Animal {}
speak(a:Animal) := a.name + " makes a sound"
speak(d:Dog) := d.name + " barks"
for pet in [Animal("Kitty"), Dog("Rex")] { print speak(pet) }   # decided at run time
```

Every typed argument takes part, not only the first (multiple dispatch, as in Julia):
```warp
class Ship{}; class Rock{}
collide(a:Ship, b:Rock) := "crash"
collide(a:Ship, b:Ship) := "bump"
collide(Ship(), Rock())   # crash
```

When no method fits, or two fit equally well, the error says which methods there are and what to define:
```text
area(circle(1))   # area has no method for circle; methods: area(square), area(rect); fix: define area(s:circle) := …
meet(Dog(), Dog()) # meet(Dog, Dog) is ambiguous: meet(Dog, Animal) and meet(Animal, Dog) fit equally well
```

A method named like a field keeps both: `b.size` reads the field, `b.size()` and `size(b)` call the method, and the
definition warns about the double meaning.

The standard functions of lists, maps and texts (`unique`, `take`, `merge`, `words`…) need no `use`, called either way.
See [[polymorphism]] and samples/types/dispatch.warp.

## Answering or changing

Ideally a function either returns a value or changes its arguments, not both. A changing function that could be mistaken for an answering one ends in ! by convention, and returns nothing: sort!(xs: list) := …

This is a convention, not enforced.

## Calling and passing functions

- `def f(x) { x * 2 }` defines with a brace body; without `def` (or fun, fn, function) a brace after a call is a block
  argument: `g(2) { 1 }` calls g.
- A list word may follow its value: `[3, 1, 2] sorted` is `sorted([3, 1, 2])`.
- `double all [1, 2]` maps (`[2, 4]`); `all xs are even` and `is any xs even` test every or some element.
- A glued `(` calls a function value: `(x => x * 2)(5)` is 10, `adder(5)(1)`, `fs[0](3)`; between numbers it stays a
  product, `(2)(3)` is 6.
- `function add` and `&add` refer to a function without calling it; in a list or text it shows as its name, `f.name`
  is its name, `type(sqrt)` its signature. `[1.7, 2.2].map(floor)` passes a builtin.
- `sum := fold +` folds with an operator; `x | f | g` pipes (`2 | square | sqrt` is 2), while `|` and `&` of two whole
  numbers combine bits (`5 | 3` is 7).
- Named arguments may come in any order, `f(b: 1, a: 5)`; a preposition labelling an argument takes a colon,
  `move 1 from: 2 to: 3`.
- A declared scalar parameter broadcasts over a list: `f(x: float)` applied to `[1, 2]` gives a list.
- With a function f, `f - x` is `f(-x)`.
- `infix operator ⊕ := left + right` declares an operator (see [[operator]]).
- `random` is a float in [0, 1); `random(a, b)` a number between a and b (see [[random]]).
- Parentheses in a definition head are optional: `square x := x*x`, `add a b := a + b`.
- Minus binds weaker than a call: `-f x` is `-(f x)`, so `1 + -floor 2.5` is -1.
- A phrase is a function called with named arguments: `give(v, to) := v + to; give 2 to: 40` is 42.
- `f() as int := 3` reports its result as int (`f(): int := 3` reads the same; `warp fix` writes `as`); a C-style typed
  parameter `f(double x)` is warp, the preferred result form is `f(type x) as type := …`.
- A name with several definitions used as a value is its overload set: `[1, 2].map(quoted)` dispatches each call. A
  bare name of an overloaded function with a nullary variant calls that variant (`f() := 3; f(x) := x; f + 1` is 4).
- Named arguments are written `f b: 1 a: 5`.
- A call with more arguments than parameters whose last parameter is a list gathers the rest into it:
  `total(xs: numbers) := sum(xs); total 1 2 3`.
- Beside `f(g: function)`, a function-type parameter `f(g: (int, int) -> any)` is more specific and wins.
- A function type is written as its signature prints: `(float) -> float`, `(int, int) -> int`, and `float -> float` for one
  parameter. `=>` belongs to lambdas and rules, never to a type.
- Among variants told apart only by result type, the one declaring no result is the default: a call no type is expected
  of takes it (`half(x) := x /! 2; half(x) as float := x / 2; half 7` is 3, `y: float = half 7` is 3.5). An expected type
  comes only from a declared variable, a typed parameter, a declared result or `as`; arithmetic gives none (`half 7 * 1.0`
  is 3). Without a default, an untold call is an error naming the variants and the explicit form (`y: text = render "f"`).
  Two defaults, or a default whose result a typed variant declares, are refused.
- Library code keeps its own words: after a program's `round(x) := 0`, the library's `round_to(2.345, 2)` is still
  2.35. A program's own definition, C style included, shadows a library word for the program's calls.
- `m.ms` reads the member, also when the program defines a nullary `ms()`.
- `time { … }` measures a block; `time 6` stays the conversion to Time.
