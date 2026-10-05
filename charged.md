# Charged and uncharged: when code runs

[[Code]] is [[data]] that is charged. This page is the specification of *when* an expression is evaluated.
Where another page ([[evaluation]], [[assignment]], [[quote]], [[data]], [[code]], [[full-evaluation]]) disagrees,
this page wins. Decided by the user on 2026-10-05; not implemented yet unless marked ✅.

Goal: as general as lisp (code is data, data can be run, functions can take unevaluated arguments), and as foolproof
as possible: the timing of every expression is visible where it is written, a typo never silently becomes data, and
every surprising case is a loud diagnostic at the place where it was written.

## 1. Default: programs are code, data files are data

* A program (a `.wasp` file run or compiled, the playground, `eval`) is **code**: every word must resolve. An unknown
  word applied to a value (`cube 3`, `cube(3)`) is the error `undefined function: cube`.
* A data file (`warp data <file>`, `parse_data`, `ParserOptions::data()`) is **data**: nothing is evaluated, `(cube 3)`
  `[cube 3]` `{cube 3}` are lists, `print 3` is the symbol `print` and the number 3.
* Inside a program, data is written explicitly (section 4). A later *script mode* (the shell, [[REPL]]) may keep
  assignments symbolic as [[evaluation]] describes; it is not defined yet.

This is the main difference to lisp: lisp quotes data inside code; wasp needs to quote it only there, and a whole
file of data needs no quoting at all.

## 2. Three timings, four forms

| form | name | evaluated | type of the name |
|---|---|---|---|
| `x = expr` | charged value | **now**, once | the value's type `T` |
| `f := expr`, `f x := expr`, `f be expr` | deferred (expression form) | on **every use** | a function `() → T` / `X → T` |
| `def f(x): …`, `def f {…}`, `to f x: …`, `fun f(x){…}` | deferred definition (*def = deferred*) | on **every call** | a function |
| `x : expr` | uncharged | **never**, until `x!` | `quote` |

`:=` and `def` share one timing: `:=` is the expression form, `def` the statement form. Both behave like Python's
`def` (section 3). The once-lazy reading of `def` (evaluated on first use, then cached) is dropped: its evaluation
order would be hidden.

```wasp
y = 3
x = y*y        // 9, now
z := y*y       // deferred
w : y*y        // uncharged: the expression y*y
y = 4
x              // 9
z              // 16, evaluated at this use
w              // y*y, a quote
w!             // 16
```

## 3. Deferred bodies behave like Python functions

* **Free variables are read at call time** (Python's late binding), but a free variable that **changes** after the
  definition must be declared: `y=3; def z(): y*y; y=4; z()` is a compile error at `y=4`: "z reads y (line 1):
  declare `global y` in z to read its current value, or pass y as a parameter". With
  `y=3; def z(): global y; y*y; y=4; z()` → 16. This replaces the by-value capture of D7 (open_decisions.md,
  2026-10-02). Details:
  * a free variable that is never reassigned needs no declaration (it is a constant, see below);
  * in-place mutation counts as a change (`xs.add(1)` for a list z reads);
  * a variable of an enclosing function is declared `nonlocal y` (Python);
  * `global y` marks z as reading shared state: z is not [[pure]], so it is neither folded nor memoized.
  Python needs `global` only for writes; wasp also for reading a changing variable, so the dependency on later
  state is always visible in the function.
* **Loop variables need no declaration:** a function created inside a loop that reads the loop variable captures that iteration's
  value. `fs = []; for i in 0..3 { fs.add(x => x + i) }; fs#1(0), fs#2(0), fs#3(0)` gives 0, 1, 2, not
  Python's 2, 2, 2.
* **Assigning an outer variable** inside a body needs `global x` (Python's `global`); without it the assignment is a
  local and a hint names `global x` ✅ (analyzer).
* **Default arguments are evaluated per call**, not once at definition (Python's shared mutable default is a
  footgun; wiki/Footguns.md) ✅.
* **Call arguments are evaluated before the call** (strict), unless the parameter is declared `block` (section 5).
* **Effectful getters:** a deferred field or zero-parameter definition whose body has effects (`{id := next_id()}`,
  `now`) is allowed but gets a got-it warning at the definition: "id runs next_id() at every read; write id = … for
  one value". Pure bodies get none: for a pure expression the timing cannot be observed (wasp's [[effects]]).

### Precomputed and precompiled paths

"Every call" is the *meaning*, not the machine code. The compiler may compute anything earlier whenever no program
can tell the difference, that is for every [[pure]] part whose inputs are known:

* **Constant calls are folded:** a pure call with constant arguments is computed at compile time and replaced by its
  value (`def fib(n): …; fib(10)` compiles to `55`).
* **Constant free variables are folded:** a free variable that is never reassigned after the definition (no
  late binding can be observed) is inlined as its value; a reassigned one must be declared `global` (above) and
  stays a read at call time.
* **Invariant parts are hoisted:** inside a body, a pure subexpression that depends on neither the parameters nor a
  reassigned variable is computed once (at compile time, or at the first call), not at every call.
* **Pure functions may be memoized:** results of a pure function may be cached per argument (`fib` without
  exponential blow-up), at the compiler's discretion or on request.
* **Specialized paths:** a call with some constant arguments may get its own precompiled variant (partial
  evaluation), e.g. `power(x, 3)` → `x*x*x`.
* **Never precomputed:** anything with effects (I/O, `now`, `random`, mutation, task operations) and every read of a
  variable that is reassigned; these run at every call, in order.

So `def` is Python's semantics with a compiler's speed: the observable behaviour is per call, the work is done as
early as purity allows. The same applies to `:=` and to deferred object fields.

## 4. Uncharged data inside programs

Three ways, one meaning: an unevaluated Node of type `quote`.

* `x : expr`: the binding is uncharged.
* `quote expr` / `data expr` prefix (synonyms; the name `quote` is provisional).
* **Words in object fields:** `{color: red}`, `[red, green, blue]` with `red` undefined: the word is the symbol `red`.
  A got-it warning appears only when it is one edit away from a defined name (`{age: agee}` → "did you mean age?").

Inside objects the same four operators apply:

```wasp
a = 1; b = 2
o = {
  s1: a+b     // uncharged: the expression a+b; o.s1! is 3
  s2 := a+b   // deferred getter: computed at every read
  s3 = a+b    // charged: 3
  age: 3      // a literal is the same under every form: no warning
}
```

Footgun guards:

* **At the definition, not at the use:** a *computed* expression after `:` in code (`s1: a+b`, not a literal and
  not a plain word) gets a got-it warning where it is written: "s1 keeps the expression a+b; write s1 = a+b for its
  value". Literals and words never warn, so JSON-shaped data stays silent.
* **The type is visible:** using a `quote` where a value is needed (`o.s1 + 1`) is a type error with the fix
  (`o.s1!` or `s1 = …`), never an automatic evaluation.
* **Not uncharged:** `:` keeps its other meanings, decided by position: a type after a field name declares a field
  (`person{name:text age:int}`), named call arguments are evaluated (`f(x: a+b)`, call arguments are strict), the
  colon of a block or branch (`to square x: x*x`, `if c: x else y`) is syntax, and a data file is all data anyway.

## 5. Running data: `!`, and `block` parameters

* `x!` evaluates a quote **once**: one level of quoting is removed. `x!!` (or `interpret x`) evaluates fully,
  including nested quotes ([[full-evaluation]]).
* **Names inside a quote resolve where `!` is written** (it is data, not a closure; lisp's eval). Because this is
  not hygienic, when the quote is a constant (known at compile time, the usual case) every name is resolved at
  compile time at the `!` site and an unresolved one is an error there; a name that resolves to a *different*
  binding than one visible where the quote was written gets a got-it warning.
* `!` on a quote known only at run time needs an interpreter inside the WASM module: later. Until then it is the
  error "x is only known at run time: `!` needs a constant quote".
* `help = {print: "there is help"}; help!` runs the object as code: each `key: value` becomes the call
  `key(value)` (`print "there is help"`).
* **Lisp macros without macros:** a parameter declared `block` (synonyms `code`, `quote`) receives its argument
  unevaluated, as a quote that the body runs with `!` when it wants to:
  `unless(c, body:block) := if !c: body!`. The laziness is visible in the signature, so the call site looks normal
  and the IDE marks such arguments.

## 6. Brackets in code

| | data file | program |
|---|---|---|
| `( … )` | list | group or call |
| `[ … ]` | list | list of *evaluated* elements; plain words are symbols (section 4) |
| `{ … }` | list / map | object (`key: value` entries) or block (statements, evaluated now with `=`, deferred with `:=`) |

A word applied to a value inside brackets is code too: `[cube 3]` with `cube` undefined is the error (P62); write
`quote [cube 3]` for the data. A comma tuple `(frobnicate, 3)` is code as well (open: P63).

## 7. Removed from the wiki

* "angle is *data default*: anything which is not a function is treated as data" ([[evaluation]]) → section 1.
* `f = now # charged symbol: evaluated whenever the symbol f occurs` → `=` evaluates now; deferred is `:=`.
* "semi charged `:=` … charged code `def` … evaluated upon partial evaluation of the parent context" → section 2.
* `{} denotes data by default` → section 6.
* `square = x*x # todo: error, or treat as :=` → error `undefined variable: x` (programs are code).

## Open

* The word `quote` (user: "not sure if I like the word quote for data that could be code"): alternatives `data`,
  `uncharged`, `code`, `literal`.
* Script mode (shell): symbolic assignments, symbolic printing (evaluation.md's `z = y*y` before `y`).
* Run-time `!` (an interpreter in WASM).
