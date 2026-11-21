The class keyword marks definition of a [[type]]:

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

Again we have the concept of [[matching]] by type name: The field email is inferred to have type Email.

An instance built by position reads by position too, its fields in the order the class declares them:

```warp
class Point { x: int; y: int }
p = Point(2, 3)
p#1   // 2, as p.x
```
## Names of several words

A class name may be several words; together they are one name, written with a hyphen when printed:

```warp
class full name { given:text; family:text }
ann = full name{given:"Ann", family:"Lee"}
type of ann     // full-name
ann.family      // "Lee"
```

The spaced words name the class wherever it is used, also as a parameter type (`to greet a full name: …`).
*Planned:* fields named by several words, `first name` and `last name` (card multi-word-fields).

## Defaults, receivers and inheritance

- A field given a value declares its default and takes its type from it: `class Animal { name: "?" }` is
  `name: text = "?"`. A plain `pi = 3` in a class body is a per-instance default; shared members need `static`.
- Inside a method, bare member names, fields and methods, read the receiver: `inc() := { c = c + 1 }`, and `k.inc()` updates k;
  `twice() := { inc(); inc() }` calls k's inc on `k.twice()`. A parameter or local of that name hides the member.
- A body definition without parentheses is a getter: `double := v * 2` is read as `box.double`.
- `init` is the constructor; `class B extends A` (or `class B < A`) inherits A's fields.
- An object shows as its constructor form, `Point{x: 1, y: 2}`.

## A class as a parameter or variable type

A place typed by a class, a parameter `f(d: Length)` or a variable `d: Length = v`, takes:
- a value of the class or of a class extending it: `class C extends A {}; f(a: A) := a.x; f(C(4))` is 4;
- for a class extending none, also an instance or map with all its fields: `f({x: 3})`;
- what a conversion to the class makes: with `use units`, `f(5)` for `f(d: Length)` is 5m.

Anything else is refused: `f takes a Length, not 5s (a Time)`.
