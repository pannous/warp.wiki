# alias

Aliases are an important mechanism in angle to norm synonyms.

The idea is that developers don't need to memorize specific variants (length, size, count) but are directed to the standard (correct/main) form. The normed synonym is handled at an early system level, similar to how in python the '+' operator resolves to the method 'add' on objects.

# cross resolution
If an object defines any synonym (e.g. one of length, size, count), this property can be accessed via all forms of its aliases. <!-- todo? A compiler warning may be emitted suggesting to use the 'main' form. -->

# ambiguous resolution

If an object defines multiple synonymous properties (e.g. length, size, count) these can still be used individually. A compiler warning may be emitted, warning
developers that they are overloading aliases.

# adding aliases

aliases can be added at compile time and runtime via keyword `alias` :
`alias length => count` (the new name points to its meaning) or `alias count <= length` (the same, canonical word first).
The arrow says which word is the standard form; plain `alias length = count` is refused with that fix, and `warp fix`
rewrites it.

# aliasing internal keywords

internal keywords can have aliases too, similar to c's `#define`, but they need to be quoted as [[symbol]] :

`alias typedef => :alias`

# type aliases

`type Long = int` names a type, the same type under another name; `is` tests the type it names, enums too:

```warp
type Long = int
x = 3
x is Long       // yes
"a" is Long     // no
30 is Long      // yes
```

`type Color < int` declares a subtype: a Color is an int (every int word, operator and int parameter takes it), an
int fills a Color place, and Color may add or override words, its own printing:

```warp
type Color < int
format Color c as text := "color " + (c as int)
"" + (5 as Color)   // "color 5"
(5 as Color) + 1    // 6, a plain int
3 is Color          // yes
type Age < duration
3 years is Age      // yes (planned: card age-type-duration)
```

A list type too, a plural type word or a type phrase:

```warp
type Bytes = list of byte
f(b: Bytes) := #b
f([0x00, 0x61, 0x73, 0x6D])       // 4
```

An alias is only another name. When the values are something of their own, say wasm code that prints and checks
itself, declare a subtype: `type Code < list of byte` (planned: card subtype-of-phrase).

The `alias` syntax of other aliases is planned too:

```text
# not yet: alias declarations (card alias-declaration)
alias u32  => unsigned int
alias i32u => u32
```

# aliases.wasp

#operator alias are important for unicode :
The following shall be mapped early to minus early in parsing (done: `5 – 3` is 2):
```text
0x2010  8208    HYPHEN  ‐
0x2011  8209    NON-BREAKING HYPHEN ‑
0x2012  8210    FIGURE DASH ‒
0x2013  8211    EN DASH –
0x2014  8212    EM DASH —
0x2015  8213    HORIZONTAL BAR  ―
```

etc

range

# aliases in wasm

To express aliases inside wast/wasm use the `_alias_` naming convention prefix:

```wasm
	(export "log10"        (func $log10))
  (export "_alias_log₁₀" (func $log10))
  (export "_alias_₁₀⌞"   (func $log10))
  (export "_alias_10⌞"   (func $log10))
```

Angle takes care of the semantics.

⚠️ Todo: does wasp have access to the (func $log10) name? otherwise this convention is dependent on previous declaration of `(export "log10" (func $log10))`.

Ugly workaround: `(export "_alias_log₁₀__log10")`

# Todo how to norm?

when to warn developers about the standard form and when not:

```text
"⚠️ log₁₀ is alias of log10 :
1. convert this log₁₀ to log10
2. convert all  log₁₀ to log10
3. convert this log10 to log₁₀
4. convert all  log10 to log₁₀
5. ignore this
6. ignore all alias warnings for log₁₀
Your choice will be stored in alias-preferences.wasp and can be edited any time. (*planned*, card alias-preferences) 
Your preferences it will still be normed to the Angle default standard alias when using git.
"
```
