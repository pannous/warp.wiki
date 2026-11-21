A rule rewrites code that has one shape into code of another, before the program is typed. Rules are written in
warp and read like any code, so a pattern is written in exactly the language it matches.

    pattern Braces = { $statements... }
    rule if $condition... then $then... else $else... => If($condition, $then, $else)
    rule $x.$f($arguments...) => $f($x, $arguments...)

## Holes

- `$x` takes one item, `$x: Type` one item of that type: a shape (`Node`, `Symbol`, `List`, `Key`, `Text`, `Number`,
  `Char`, a declared pattern) is checked when the rule is tried; a value type (`$k: int`) when the program is typed.
- `$xs...` takes as few items as let the rest match (all that remain when it is last): `if $c... then $a...` stops
  the condition at the first `then`. In the output `$xs...` splices the items, `$xs` writes them as one node.
- `($p => $r)...` takes items that each fit `$p => $r`; in the output `Arm($p, $r)...` writes one Arm per match.
- `$f: function` takes a name the declarations in force declare as a function; `$p: predicate` one declared as a test of
  one value with a bool result: `rule $x is $p: predicate => $p($x)` turns `xs is empty` into `empty(xs)`, while
  `4 is double` does not fit when `double` gives a number.
- `$x: value` takes code that typing gave a value of any type: `x + 1` fits, a call of no result or a `return` does not.
- `rule … where script => …` fires only where the code carries that fact, `script` being the block of a program run as
  a script, and only once: what it writes carries no fact of it. `rule (Block $statements... $last: value) where script
  => { $statements...; print(show($last)) }` shows a script's last value.

## Output

- `rule P => A; B` writes two statements.
- `If($c, ø, $body)` in the output builds the declared pattern's node; any other capitalized call stays a call.
- `rule P => refuse "fix-it"` refuses what P matches with that message, e.g. the dangling else
  `if a then if b then x else y`.
- A name the output binds by itself (`t = $a`) is fresh at each use: rules are hygienic.
- A word the output spells itself means the function of that name, even past a program's variable of that name:
  `x == ø` stays `missing(x)` beside a variable `missing`.

## Choosing and stopping

Among the rules that fit, the most specific (most literal parts) wins; two equally specific ones are refused, naming
both. A node is rewritten until no rule fits, then its parts. A set of rules that could rewrite forever is refused
when loaded: a rule's output may lead back to its own head only if each rule on that cycle writes less than it
matches.

## Scope

A module's rules apply to the program that uses it: `use` and `rule` build the language a program is written in.
