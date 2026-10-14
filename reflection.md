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

### Doc strings

A function describes itself with a text as the first statement of its body, as in Python. That text is not run:

```warp
fun twice(x) {
	"doubles a number"
	x*2
}
twice.doc       # doubles a number
```

The comment right above a definition is its doc too:

```warp
# doubles a number
twice(x) := x*2
help(twice)     # twice(x) -> int
                # doubles a number
```

`help(f)` shows the doc below the signature. A function without one has the empty doc `""`; a body that is only a
text keeps it as its value.

## Modules

`help` of a standard module lists its words, as `warp help sound` does. `help` of one word gives its head and the
comment above it, and `function(name).dump` gives its definition as written:

```warp
use sound
help(midi)              # midi(pitch)
                        # the MIDI note nearest a frequency: midi(C4) is 60, midi(440Hz) 69
for trick in dir(sound): print function(trick).dump
```

A `help(x)` on its own line prints, as in Python; `t = help(x)` only keeps the text. The name can come at run time, like `trick` here. `function beep` is the function beep itself, while `function trick`
of a variable holding a name means the word with that name. A name that isn't a word is an error naming it.
Runnable: samples/sound_features.warp.
