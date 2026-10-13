`bool` is its own type with two values, `yes` and `no` (`true` and `false` are the same values). A bool prints as yes
or no and acts like the numbers 1 and 0:

```warp
yes + 1       // 2
no == 0       // yes
yes == 1      // yes
bool(0)       // no
```

Only the number 0 equals `no`. Empty values such as `''`, `[]`, `{}` and ø are not equal to `no`, but they are falsy:
an `if` or `while` treats them as no, see [[Truthiness]]. Arithmetic on ø stays an error: `() + 1` is "cannot extract a
numeric value from ø".

`bool(x)` gives the truthiness of any value: `bool([])` is no and `bool([0])` is yes (*planned* for collections,
card bool-of-collection).

A text becomes a bool with `as bool` (an `if` still takes every non-empty text as yes, `"0"` too; question sent to
the Interviewer): the words no, false and 0 and the empty text are no, any other text is yes:

```warp
"no" as bool       // no
"false" as bool    // no
"hello" as bool    // yes
```
