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


# Whole numbers, rounding and division

A whole value shows its type as `nat` (`type(3)`), a declared int as `int`. Ints that outgrow 64 bits grow into big
ints instead of trapping: `xs = [2^62]; xs#1 * 4` is 18446744073709551616. A power of exact numbers stays exact; the
float power runs only for floats. `number` keeps an exact value, only `float` converts. A bool acts as its number in
any operator (`yes * 3` is 3), and an element-wise operator applies to a plain number too (`3 .* 3` is 9).

`round` rounds halves away from zero (`round(2.5)` is 3), `⌊x⌋` floors, `⌈x⌉` ceils and `x as int` truncates toward
zero (`-2.7 as int` is -2). `x /= y` is exactly `x = x / y`, and an `x: int` keeps a whole number (`x: int = 7;
x /= 2` gives 3). A fraction reaching a declared int result is an error: declare number, or truncate with `as int`.

Exact numbers raise divide by zero, which `try` catches (`try 1 / 0 else 7` is 7); computed floats give ∞ and NaN as
IEEE says. `10%` is 1/10 and `50 % of 200` is 100, while infix `%` stays the remainder. English number words are
numbers where nothing of that name is bound: `one plus two` is 3. `x ↑ n` is the power of a whole n and `x ↓ b` the log base b.

# Uncertain values

`x ± r` is a worst-case interval (lib/uncertain.warp): `(5 ± 1) + (2 ± 1)` is 7.0 ± 2.0. It shows only the digits its
spread justifies, two significant digits of the ± part: `(6.0m ± 0.3m) * (2.0m ± 0.2m)` is 12.0 ± 1.9m², never
13.860000000000001. A comparison of two ± values answers only when it is certain.

A glyph number `3½`, `2¾`, `½`, `-1¼` is one numeral shown as a decimal (3.5, 2.75, 0.5, -1.25). An exact quotient
whose decimal never ends shows its period overlined, `real x = 2; x / 3` is 0.6̅; terminating quotients stay plain
decimals.
