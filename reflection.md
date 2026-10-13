# reflection

A program can look at its own classes, objects and functions. `dir` lists the names a value has:

```warp
class Point { x: int; y: int; length() := sqrt(x*x + y*y) }
p = Point(3, 4)
dir(p)          # ["x" "y" "length"]
```

`p.fields` and `p.methods` split them, `p.class` is `Point`, `type(p)` its type. `dir` of a list or text lists its
type's methods, as Python's `dir` does; of a map, its keys.

`help(Point)` describes a class in a few lines:

```text
class Point
fields: x y
methods: length
```

## Functions

A function knows its parameters, signature, body and effects:

```warp
area(width: int, height: int) := width * height
area.params      # ["width" "height"]
area.signature   # (width:int, height:int) -> int
area.dump        # area(width:int, height:int) := width*height
```

`area.body` is the body alone, `f.effects` what it does besides computing (`IO` for printing, [[effects]]); `dir(area)`
lists these words. The words take the function itself, never call it.

A real field always wins: an object with a field `params` gives its field. Runnable: samples/reflection.warp.
