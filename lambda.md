lambda see [[closure]]s

The javascript closures notation x => x*x is beautiful but a bit hard to type  
`square = x :: x*x`
 
`square x := x*x` only makes sense for named functions

## Runs today (warp)

A lambda's parameters may declare their types; a function value picked from a list is called where it is picked:

```wasp
half = (x:float) => x / 2
half(3)
```

```wasp
fs = [x => x + 1, x => x * 2]
fs[1](3)
```
