# Fractions

Helpers over warp's exact rationals (1/3 stays exact): parsing "1 1/2" and decimals, exact float values, limit_denominator, mixed numbers and continued fractions. print shows a rational as a decimal, so the examples write them with mixed_text or numerator/denominator.

```warp
use fractions
```

## Examples

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.

```warp
mixed_text(parse_fraction("1 1/2") + 1/4)
```
→ `1 3/4`

```warp
mixed_text(parse_fraction("7/4"))
```
→ `1 3/4`

```warp
x = from_decimal("0.125")
text(numerator(x)) + "/" + text(denominator(x))
```
→ `1/8`

```warp
mixed_text(limit_denominator(3.14159265, 100))
```
→ `3 14/99`

```warp
continued_fraction(parse_fraction("415/93"))
```
→ `[4, 2, 6, 7]`

Source: [lib/fractions.warp](https://github.com/pannous/warp/blob/main/lib/fractions.warp). Back to the [[library reference|library-reference]].
