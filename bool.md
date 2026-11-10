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

`bool(x)` gives the truthiness of any value: `bool([])` is false and `bool([0])` is true.

`as bool` and `bool(text)` are conversions: they read the word, as `"80" as int` gives 80. The words no, false
and 0 and the empty text are no, any other text is yes:

```warp
"no" as bool       // no
bool("0")          // no
"hello" as bool    // yes
```

A condition does not convert: `if` takes every non-empty text as yes, so `if "0" {1} else {2}` is 1.

`type(yes)` is bool. Loose equality reads a bool as its number, strict equality compares the type too: `0 == false` is
yes, `0 === false` is no. JSON's true and false read as yes and no, and a bool slot takes 1 and 0 besides yes and no.

Predicates give bools, never 1 or 0: `is_even 4`, every `is_…` word, `starts_with`, `ends_with`, `contains` and `in`
(`2 in [1, 2]` is yes, as `[1, 2].has(2)`; the position is `index_of`). A branch keeps its value's own kind, the bool
mark included: `c = no; if c then 2 else true` is yes, not 1.
