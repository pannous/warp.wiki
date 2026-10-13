The try keyword, similar to Ruby, extends the simple Java mechanism and even the advanced Swift mechanism:
Instead of 
```swift
        guard let item = inventory[name] else {
            throw VendingMachineError.invalidSelection
        }
```
Angle gives you
```
try item = inventory[name] else invalidSelection
```
Once an error is assigned to a variable (item), it behaves like an unfulfilled optional:
calling e.g. `item.count` without [[elvis]] operator `.?` activates the throwing of the exception, in this case the invalidSelection Error.


Instead of 
```swift
        guard item.count > 0 else {
            throw VendingMachineError.outOfStock
        }
```
In the assert macro, the else block is implicitly throwing:
```
assert item.count > 0 else outOfStock
```

### Without try: `failed`
A function that returns an error value needs no try at all: the caller tests the result.
```wasp
f(x) := if x < 0 then error "neg" else x
r = f(-1)
if r failed then 1 else 2   # 1
```
`try` is for raised errors (`raise`, `1/0`, an index out of range), which propagate instead ([[Error]]).
A bare `try`, no `else`, keeps the raised error as its value, so `failed` tests it the same way:
```wasp
r = try 10/0
if r failed then 1 else 2   # 1
```