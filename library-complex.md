# Complex numbers

A Complex(re, im) class with + - * / and ==, polar form and the principal exp, log, sqrt, pow, sin, cos. No literal syntax; a plain number on the left of - and / needs csub and cdiv.

```warp
use complex
```

## Examples

```warp
(Complex(1, 2) * Complex(3, 4)).text()
```
→ `-5+10i`

```warp
complex_sqrt(-1).text()
```
→ `i`

```warp
complex_abs(Complex(3, 4))
```
→ `5`

```warp
complex_near(complex_exp(Complex(0, pi)), -1, 0.000000001)
```
→ `yes`

```warp
csub(10, Complex(1, 1)).text()
```
→ `9-i`

Source: [lib/complex.warp](https://github.com/pannous/warp/blob/main/lib/complex.warp). Back to the [[library reference|library-reference]].
