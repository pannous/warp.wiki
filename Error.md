An error is a value: a function returns it, and the caller asks `failed`, no try or catch needed.
```wasp
f(x) := if x < 0 then error "neg" else x
r = f(-1)
if r failed then 1 else 2   # 1
```
`r.message` is its text (`"neg"`), `r is failed` the same test, `f(3)` fails nothing (2). A *raised* error (`raise "neg"`,
`1/0`, an index out of range) is not handed back as a value: `r = 10/0` stops the program. A bare `try` turns it back
into a value, `try … else` or `catch` handles it ([[try]], [[Exception]]):
```wasp
r = try 10/0
if r failed then r.message else 2   # "divide by zero"
```

A raised error names where it happened, line and column, and points at the code:
```text
f(x) := 10 / x; f(0)
» Error("divide by zero at 1:9")
  1 | f(x) := 10 / x; f(0)
    |         ^^
```
The position is the operation that failed, also when it runs inside a function called elsewhere.

Errors and exceptions in angle are tightly linked with the concept of optionally in variables:

The function `parse string as int?` either returns an int or a typed error "missing int" `!int` with associated (?todo) type format error or number to large etc

The result can be handled positively:  
` if result { print "we have a number %d" % result }`  
` if no result { print "parse did not return a number" }`  
` if result failed { print "we have an error %e" % result }`  or   
` if result failed { print "we have an error %s" % result.error }`  
` on error { print "we have an error %e" % error }`  

Just like in swift [[optional]]s can be unwrapped with tailing `!` which throws if the variables value is missing or erroneous.

### Errors vs exceptions / signals
Errors are non throwing value types, exceptions are ... special: they will propagate through the call stack unless they are explicitly caught, unlike in Java and similar languages, the try keyword is not necessary to catch errors, and a catch statement outside a block will catch all exceptions for its declared method:
```text
# not yet: catch blocks (card catch-blocks)
fun do_dirty_stuff(){
 eat ()
 drink ()
 catch (no food){}
 catch (drunkenness){}
 on error{}
}
```

Works now: a handler attached to a function from outside. Every call of the function that fails has the handler's value, as if its body were `try body else handler`:
```wasp
divide(x) := 10/x
on error of divide { 0 }
divide(0) + divide(5)   # 2
```
`on error of f: 0` and `on error of f do 0` are the same.

Exceptions can be converted (back) into errors with the `try` keyword:
`int? i=try parse (string)`  needs no further catch block

Exceptions are special [[signal]]s
Because errors have their own value mechanism, using signals for control flow is encouraged:
```
fun check the surroundings {
  if man nearby: 
    raise stop the machine!
}

fun main {
 go check the surroundings // asynchronous
 on stop the machine{
  cancel everything
  panic
  exit
}
}
```

### When do functions throw, when do they return optionals?
To avoid function coloring, we may introduce the following convention:
`int i= parse (string)` is legal but marks the containing function as potentially throwing
`int? i= fun (string)` catches any potential integer errors, but not exceptions  
functions explicitly marked as throwing need not return optional values:
`parse string as int may fail` is identical to
`parse string as int?`
Only when there are multiple return values will these notations differ.

Note that `no result` is [[true]] both for missing and erroneous objects, which might be sufficient for most control flow, otherwise one can distinguish  with `result == 0` == `result null` `result missing` `result empty` and  `result failed`
