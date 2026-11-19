# equality

Two variables or data node_pointer are equal if the types are [[compatible]], and if for every field, the values in both
records are equal. The equality comparison descends into children with other children, but value focussed: a:{x:
{y=3.0}}and b:{x:{y=3}} are equal, because the root name is considered the variable name and the fields x=3.0 (float)
and x=3 ([[int]]) are [[compatible]].

## Types and functions

`==` between types is exact, `is` is the subtype test: `type(2) == type(3)` and `type(0) is number` are true,
`type(0) == number` is false. A value never equals a type: `3 == int` is false, with a hint toward `is`. Nor
is a type a text: `type(x) == "int"` is false, with a hint toward the type word `type(x) == int`.

Function values are equal when their written definitions (parameter names aside) and captured values are:

```warp
make(n) := (x => x + n)
make(1) == make(1)   // yes
make(1) == make(2)   // no
```

## The four comparisons

From loosest to strictest; each one that holds makes every looser one hold too.

| written | asks | who answers |
|---|---|---|
| `a ~ b` | (roughly)similar | the class: `similar(other)` |
| `a ≈ b` | circa/approximately | the class: `approximately(other)`; numbers within rounding |
| `a == b` | equal/same | the class: its own `==`; without one, equal field by field, lists item by item |
| `a === b` | identical | the compiler; no class can change it |

`==` is the soft comparison: it compares values, not types, so `3 == 3.0` and `0 == no` are yes, and a class decides
what equal means for it. A class that defines only one of `similar` and `approximately` uses it for both `~` and `≈`.

# is
is combines Different aspects of equality into one question:
• a is of a derived type 'isa'
🌀3 is number
yes
🌀3 is int
yes
• a is of a derivable type 'can be'
🌀3 is i32
yes
🌀3 is i64
yes
• a is 'equal':
🌀3 is 3
yes

```warp
class Point { x: int; y: int }
Point(1, 2) == Point(1, 2)     // yes: field by field
[1, 2] == [1, 2]               // yes: item by item
0 == no                        // yes
0 === no                       // no
```
<!-- TODO (warp-architect-review, 2026-11-18) what `===` asks is stated two ways:
     notes/decisions.md:136 (P207): same value and same kind of thing, `1 === 1.0` yes (both numbers), `≡` spells it,
     "identity, if ever needed, gets its own word". The user, 2026-11-18: `===` is the identity.
     They differ here: a = [1]; b = [1]; a === b   (same kind and value: yes; identity: no). -->
