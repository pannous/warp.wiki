# [[Truthiness]]

Falsey objects/constants are those that act as `false` in statements such as `if`, `while`

`if x then y else z`

The following objects behave as falsy (and would thus result in z above): 
[[0]] zero
[[false]] not true
ø empty
[[null]] non-existent, typed or untyped ≈ nil, ø  
() empty list / [[node]] / set / [[block]] `{}` `()` `[]` etc?
[[unknown]] maybe existent
[[undefined]] maybe-existent, maybe error
[[missing]] existent but absent and [[required]]?
[[error]] internal error
empty objects like cat{}   (edge case, as soon as they have fields they are truthy!)

<!-- Internally they are those with `explicit operator Node::bool()` == false -->

A class overrides its truthiness by defining empty(b: Bag): bool ?

`if b, if no b, not b and b is empty`

all follow from it, since truthy(x) is defined once as not empty(x).

<!-- TODO That is not how wap works today. Today the word a class has to define is truthy, and x is empty is handled separately in wap/core/analyze/conditions.wap. Making empty the one word means ... 
Prelude: the five truthy definitions (int, float, text, list, T?) become empty definitions, plus the one derived truthy.
is empty: it becomes a plain call of empty(x), which removes its special handling from the typing stage.
Default: an instance without its own empty is not empty, so it counts as yes.

One consequence to accept: 0 is empty and ø is empty are then yes, because the same word answers both questions.
-->

ø reaching a list place turns into []
