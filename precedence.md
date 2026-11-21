Custom precedence of custom operators is a [[first class citizen]] and key [[feature]] of the [Warp](Home) programming
language. It makes many [[macros]] unnecessary and instead allows building elegant code from [[first principles]].

[[Todo]]  
Per-function precedence does NOT really increase readability or bug safety

A function written with its arguments after a blank takes the whole expression after it, up to `=`, `:=` or `->`
([[operator]]: functions group externally): `square 3 * 3` is `square(9)`, `x = square 3 * 3` is `x = square(9)`.
Write `(square 3) * 3` or `square(3) * 3` for the other reading.
A word after a number literal measures it, as glued `3ms` does, binding looser than a power and tighter than arithmetic:
`x > 1500 m` is `x > (1500 m)`, `2 m^2` is `2 (m^2)`, and `f 3 x` is `f(3 x)`.

# superscript signs bind higher! `x²⁺³ == x⁵`

## Spacing picks an operator's fixity

One rule for every operator with both a prefix and an infix form, `-` among them:
- attached only to what follows: prefix, `a -b` is `[a, -b]`;
- attached only to what precedes: postfix where it has one, else infix, `1- -3` is `1 - (-3)`;
- attached to both or to neither: infix, `a-b` and `a - b` are `a - b`.
At the start of a phrase or after another operator it is prefix. Glued to a bracket after a blank it is called like
any function, `⊕(a, b)`. An operator that has no operand to take is a name: `fold +`.
`warp format` writes out every reading spacing decided: `[a -1]` prints as `[a, -1]`.

## A program's own precedence

A declared operator joins the group its word names: `infix operator ⊕` binds like `+`, `prefix` like unary minus,
`postfix` like a superscript. `operator ⊕ has precedence above *` (or `below`) gives ⊕ a group of its own, ordered
against `*`'s. Precedence is a set of relations, not numbers: two groups no relation orders are refused when mixed
without brackets: shifts and arithmetic (`a << 1 + 2`), bit operators and comparisons (`a & b == c`).
`warp format` drops brackets that precedence makes needless: `1 + (2 * 3)` prints as `1 + 2 * 3`.
