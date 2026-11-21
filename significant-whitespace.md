Warp shamelessly has many situations with significant white-space:

Items written with no blank between them form one glued run, which reads as one item: `f(x)`, `a{x:1}`, `xs[1]`,
`a.b`, `3ms`, `a-b`, `-x`. A blank makes separate items: `a b c` is a list of three, never a call, and
`a b(c)` is two items where `a b (c)` is three. Every spacing rule below is this one rule.

* `2x ≠ [2 x]` implicit multiplication vs [[list]]s
* `1 + 1 ≠ 1 +1 == [1 1]` (addition vs sign)
* `1 - 1 ≠ 1 -1 == [1 -1]` (addition vs sign)
* `a{x} ≠ a {x} == [a x]`  // sure?
* `f() == f ()`: both call f (a space before an empty `()` changes nothing)
* friends=[bob tom]; 1.friends is bob, given the program's one-line overload `infix operator .(i: int, a: any) := a#i`; number+dot+digit is the number 1.0
* "abc"#3 = 'c' # yet with whitespace, '#' indicates comments
* `a b c:d` versus `to skin a cat : do something` vs `a :symbol`
* `xs./2 == xs ./ 2 ≠ xs ./2 == [xs ./2]` element-wise division (spaced evenly, both sides or neither) versus a
  [[path]] literal: a word starting with `./` after a space is a path, as in `write ./data/a.txt "hi"`.
  Path literals are written without quotes and preferred over path strings (`warp fix` turns `"data/a.txt"` given
  to a file word into `./data/a.txt`): `./x` current folder, `../x` one up, `~/x` home, `/etc/x` absolute,
  `^/x` beside this source file, `•/x` (`@/x`) project root, `://x` server root.

Many [[border-case]]s might be ill defined:

* `(a b):c == a b : c ≠ a b:c == a (b:c)`
* `while a < b : c ≠ while a < b:c == while a < (b:c)`
* `a{x} b{x} ≠ a{x}b{x}` (  meta field b belongs to [[property]] a, example: age{value}set{value=it} )
  todo: what did I mean in the last example? getters and setters? age{get{} set{}}??

Problematic is the [[ambiguity]] in mixing 'and', comma and other operators

```text
# two readings of one expression
x, y == a, b 
x, (y == a) , b   
```

The last reading is sometimes the desired one, e.g. in argument lists

```text
x, y as point == x, (y as point) or x, y as point == (x, y) as point == point(x,y)
```

Since these are border cases there is a compiler pragma/directive/flag to switch to each desired behavior on demand  
e.g. when parsing lisp, sexp, wasp, csv or kdl [[data]]; each such mode is also activated by file extension.

Done: compiler warning: a {x} => DYM a{x} or a,{x}  
Done: make +1 compiler warning: who writes unnecessary plus signs?  
Todo: general warning or error as in swift "inconsistent white space on both sides of operator"

# significant colon?
one day we MAY want to make type declaration keywords such as `struct point` a structural feature
`point:{x:int y:int} point{1 2}`