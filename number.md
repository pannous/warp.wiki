Number is an abstract type in Angle.

It encapsulates [[integer]] [[float]] ([[real]]) [[bignum]] [[natural]] [[rational]] and [[complex]] numbers

as well as primitive/internal types [[bool]], [[byte]] (unsigned int8), int32, i64 (always signed), [[leb128]]
and [[smart pointers]] : [[int28]] and [[int60]]

The internal number types are mostly isolated from the user facing `number` [[type]], which handles automatic casting,
up and downgrading between all different kinds of numbers: integers, reals, rational and complex numbers. Developers can
unknowingly accept an int8 and return a bignum pointer if their calculation grows out of hand. Unless they really want
all they need is number as parameter or variable type. Or no type at all if they rely on [[type inference]]

Number is usually the only type users should care about:
`fibonacci number = if number<2 : 0 else fibonacci(number - 1) + fibonacci it - 2`

They can even is_declared the number type if they want to let the [[auto-type]] compiler figure the signatures out
`fib := if it<2 : 0 else fib(it-1) + fib it - 2`

Only in specific situations, when accessing other APIs or system calls should specific types become relevant.

If developers interact with different types, the integration (casting) should be made seamless by the compiler.

# Decimals and fractions

Decimals and divisions are exact: `0.1 + 0.2 == 0.3` is true, `1/3 + 1/3` is `2/3`. A [[float]] (f64, fast but rounded)
comes only from a float source: `sin` and the other transcendental functions, `sqrt` of a non-square, fractional powers,
host values (mouse, time, audio), `as float`, the suffix `f` (`1.0f`) and e-notation (`1.5e-7`). An exact number meeting a
float gives a float (`0.1f + 0.2` is 0.30000000000000004); compare floats with `≈`, `==` on them warns.
(Decision exact-decimals, 2026-10-10.)

A repeating decimal is written with an overline on its period (U+0305 after each repeating digit) and is the exact
ratio: `0.3̅ * 3` is 1, and `1/3 as decimal` writes `0.3̅`. `0.(3)` is no repeating decimal.

The numerator and denominator of an exact number are in lowest terms; an integer has denominator 1.
These `is!` examples check the result of each expression:

```warp
is! '0.3̅ * 3' 1
is! '(1/3) as decimal' '0.3̅'
is! 'numerator(6/8)' 3
is! 'denominator(-1/3)' 3
```

# Number methods

`x.word` is `word(x)`, with or without parentheses: `x.round`, `x.floor()`, `x.ceil`, `x.abs`, `x.sqrt`, `x.cbrt`
work like `round(x)` and `sqrt x`. A field of that name wins: `{"round":7}.round` is 7.

# Upcasting

Upcasting always works and downcasting may is_declared a warning.

int28 supports automatic upgrading to int60 in case of overflows.


JavaScript Numbers are doubles, that is, 64-bit floating-point values. Such a value can contain any 32-bit integer with
full precision, but not all 64-bit ones. WebAssembly, on the other hand, has full support for 64-bit integers, the i64
type.
https://v8.dev/features/wasm-bigint
For connecting the two we now have the wasm BigInt [supported](wasm) in mayor browsers:
JavaScript BigInts can be read or written from WebAssembly memory using the BigInt proposal's BigInt64Array or
BigUint64Array In this way javascript BigInts are supported by all common desktop [[wasm]] browsers.

(unsigned) int16 (previously known as ‘word’) might be added for DOS legacy later.

Internally numbers are always assigned to the smallest type for efficiency: i32*i32=>i64 without overflow check.


### implicit multiplication
as in [[julia]] and [[math]], a number next to an object means multiplication:
```text
# x stands for any variable
3x == 3*x
```
we have a problem with [[significant whitespace]] though:
```text
# x stands for any variable
3 x == [3 x]
```
as defined by commaless [[list]] semantics

so spaced, `3 x` stays the list; only a unit multiplies when spaced (`5 m` is 5m, with a hint to write `5m`), decisions #3.

since the first case is unambivalent it works out of the box and is especially useful for [[unit]]s:
```
3km+10m == 3010 meters
```

### plate numbers

Special user types such as `phone number` and `License plate number` should be of no conflict to the built-in abstract type.

this would be hard to achieve and currently the easiest workaround is to drop the number word in those cases or hyphen it

