optional [[types]] and [[schemes]]

To avoid null errors Angle offers the swift way
```text
# one field per line, written different ways (date? is planned: card optional-date-type)
class car{
 name:string // required: a missing field is an error
 name:string! // required, said explicitly
 year:date? //optional
 year?:date //optional flow syntax
 ?year:date //ternary syntax conflict 
 brand? //optional with type name matching
}
```

Semantically optional types (should) always belong to variables or parameters: It makes sense that someone is maybe a person, but less so to say that someone is a "maybe-person".

Fields can be made required in function declarations via `with` [[keyword]] or nested [[schemas]]:
```text
# not yet: of … with definitions (card of-with-definitions)
age of car with year = car.year
age of car{year} = car.year
```

The [[scheme]] of the type can be adhoc and deep within function declarations:   
```arrival time of package{destination{address{zip or street}}} = calculate distance to zip …```
To avoid redundancy, the type scheme leafs act as local symbols, so in the above example 'zip' is available to the block.

The [[untyped]] variant would just be
```arrival time of package is calculate distance to its zip```
Relying on deep [[accessor]] [[indexing]] 

make optionally as `unknown` default but enable way to specify the requirement of fields:
```text
# sketch
to get movie time of user with name and zip:...
to place order for user with last name and address:...
```
Julia style
```text
# sketch
movie-time (user:{name, address: zip} ) = ...
```

Nested optionality thanks to Rick Hickey from closure

These required attributes can also be inferred from the compiler:
```movie-time(user)=print its name + its zip
peter{last-name=fox zip=1234}
movie-time(peter) // compiler warning/error: movie time requires peter to have a name
// extra: did you mean lastname?
```

Related: Nullable Types and Typed [[Null]].

[[Error]]s and exceptions in angle are tightly linked with the concept of optionality in variables:

The function `parse string as int?` either returns an int or a type "missing int" / typed error `!int`.
All missing / error types/value have an associated (?todo) type format error or number to large etc

The result can be handled positively:  
` if result { print "we have a number %d" % result }`  
` if no result { print "parse did not return a number" }`  
` if result failed { print "we have an error %e" % result }`  or   
` if result failed { print "we have an error %s" % result.error }`  
` on error { print "we have an error %e" % error }`  

Just like in swift [[optional]]s can be unwrapped with tailing `!` which throws if the variables value is missing or erroneous. A [[block]] is not run by `!` but by a call, `x()` (decision blocks-run-by-call, [[charged]]).

Note that `no result` is [[true]] both for missing and erroneous objects, which might be sufficient for most control flow, otherwise one can distinguish  with `result == 0` == `result null` `result missing` `result empty` and  `result failed`

See [[monad]] for abstract extension and [[pipe]] for simple syntax.

## Optional results

A function that can answer ø declares it with `?`. A plain result type that can answer ø gets a warning, and its
result is read as optional:

```warp
def half(x: int) as int { if x < 0 { return ø }; x / 2 }
// warning: half can answer ø; declare `: int?`   (the fix adds the ?)
half(-1)   // ø
```

A body can answer ø through a bare `return`, a last value that is ø, an `if` without `else`, a loop, a branch of a
choice that can, or a call of a function that can.

Lists differ: ø reaching a place declared `list` (a result or a parameter) becomes `[]`, while `list?` keeps the ø.
`[] == ø` stays no.

```warp
f(xs: list) := xs
f(ø)        // []
```

