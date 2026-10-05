> When code runs (charged, deferred, uncharged, `!`) is specified in [[charged]]; where this page disagrees, [[charged]] wins.

In the [[shell]], [[assignment]]s [[declaration]]s are treated [[symbolic]]ally!

# : := =
The operators `:` `:=` and `=` are similar with subtle differences:
`:=` binds lowest a b := c d is equivalent to (a b) := (c d)
`=` binds lower than `:'` a = b c  is still equivalent to a = (b c)
`:` the [[key]] [[pair]] operator has the highest [[precedence]] :
a : b c is equivalent to (a:b) c   EXCEPT in [[block]] expressions:
`to square x: x*x`

Other than that, both operators can be used pretty analogously.:
```
class Person { name:String age:i64 }
class Person { name=String, age=i64 }
```
# [[block]]s

`z=y*y` would be erroneous in a normal block, if y was not defined!

`z=y*y` with the same [[evaluation]] semantics is written `z:=y*y` in a normal block.

`:=` is identical to `be` [[assignment]] and [[charged]] [[method]] [[definition]] :  
```
square x be x*x
square x := x*x
to square x: x*x
```
All three are identical.

# delayed evalutation
```
y = 3
x = y*y  # immediate
z := y*y # delayed [[lambda]] [[closure]]
y = 4
x == 9   # Calculated before whye y was 3
z == 16 # re-evaluated at every use
```


# lambdas
Difference between symbolic assignment `:=`, lazy assignment `:=` and direct assignment `=` :

If symbols in the body of `:=` do not occur on the right hand side, they remain lazy symbols waiting for [[evaluation]].
```
square := x*x
x = 3
square == 9
x = 4
square == 16
```

Lazy assignment should be [[discouraged]] because it facilitates un[[pure]] code unless using the [[it]] keyword!


Direct assignment `=` evaluates all symbols not occurring on the left hand side immediately:

```
square x = x*x # ok
square = x*x # error: undefined variable x (programs are code)
x=3
square = x*x # ok, use symbol x from context
square == 9
x = 4
square == 9 # square was fully evaluated when x=3
```

Contrast the last behavior of 
`square = x*x` with  
`square := x*x`  
`square x := x*x`  
`square x = x*x`
`square = x : x*x`


# Assignment and [[object]] [[creation]]
```
foo{bar:3}   # object creation
foo:{bar:3}  # property assignment OR creation if new (nested objects)
foo={bar:3} # variable assignment (of calling context)
```

## variables vs functions
[[todo]] [[ambiguous]] assignment concepts:
```
name, age, source = "Crystal, 123, GitHub".split(", ")
name age, source := "Crystal, 123, GitHub".split(", ")
```

# [[=]]

The [[operator]] `=` and its equivalent keyboard `is` can act as 
* [[variable]] [[assignment]] 
* [[function]] [[declaration]]
* [[equality]] [[comparison]]

