> When code runs (charged, deferred, uncharged, `!`) is specified in [[charged]]; where this page disagrees, [[charged]] wins.

[[block]], [[code]] and [[closure]] are very similar concepts:  
* every [[data]] with the intention of being [evaluated](evaluation) is a [[block]]
* every [[block]] with concrete binding is [[code]]
* every [[code]] with a local-only binding is a [[closure]]

Code is Data that is charged.

Charging depends on assignment:  
`f : now` # uncharged: the block `now`, run only by `f!` (or fully by `f!!`)  
`f := now` # charged: evaluated at every use of f  
`def f(): now()` # charged definition (def = deferred): evaluated at every call, like Python  
`f = now` # a value: evaluated now, once  
  
See [[charged]] for the specification.

While code can visually appear in different forms, under the hood these are identical after parsing
```
square := it * it
square a number := number times number
to square a number {
    return number times number
}
(def square (number x) (times x x)) // lispy notation
```

[[Expression]]s can be grouped as normal [[list]]s, however curly braces `{}` are the preferred enclosure.


