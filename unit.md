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

this should be a typical case of [[ambiguity]] handled by the compiler by asking the user to specify the intent

since the first case is unambivalent it works out of the box and is especially useful for [[unit]]s:

```
3km+10m == 3010 meters
```

## Runs today (warp)

A quantity is a number with a unit, written glued (`3km`) or spaced with the short or long name (`3010 meters`).
A unit after an expression belongs to its last amount, so it binds tighter than a comparison; `in` converts:

```wasp
3km + 10m == 3010 meters
```

```wasp
90 minutes in hours
```

A variable or parameter named like a unit is the variable: `meters = 5; meters + 1` is 6, `s => s + 1` takes s.

Temperatures are units counted from a zero of their own: °C, °F and K (Kelvin).
A conversion and a comparison read each amount from its zero:

```wasp
40°C as °F
```

gives `104°F`, and `0°C == 32°F` is yes. Temperatures add only in one unit: `20°C + 5°C` is `25°C`, while
`20°C + 50°F` is an error that asks to convert one first (`50°F as °C`). They compute at compile time only for now:
in a loop or a function a temperature is a loud error.
