The ability to write functions that can operate on different types is called polymorphism, multiple dispatch or overloading.

In dynamic languages you often find beasts such as:
```text
function foo(x)
    if x is Integer
        x + x
    elif x is String
        length(x)
    else
        1
    end
end
```
This is clearly unidiomatic and should be written as
```warp
foo(x:int) := x + x
foo(x:text) := x.length
foo(x:any) := 1
foo(3)       # 6
foo("abc")   # 3
```
Each line adds a variant of `foo`; a call picks the one its argument's type fits.

An untyped `foo(x) := 1` next to typed variants is the variant for every other value:
`foo("abc")` takes the text variant, `foo(2.5)` the fallback.

Functions dispatch on the classes of their arguments ([[function#Methods]]): `sort(d:Deck)` and `sort` of lists are one function,
and `collide(a:Ship, b:Rock)` picks its method by both arguments. This is called [[multiple dispatch]].
Unlike in object orientated languages multiple dispatch functions can "belong" to multiple objects.

For example a generic function `slice fruit with tool {...}` would live outside the fruit and tool classes and be applicable to both.

One big disadvantage of the functional approach, besides discoverability, is lack of encapsulation and private access. This can be alleviated with modules (in case of Julia)

### One lookup for every word

`x.word`, `x.word()`, `word(x)`, `word x` and `word of x` are one call, found by one lookup. The most specific meaning
wins:

1. a variable or parameter in scope (bare words only): `random = 4; random`
2. the receiver's own member: a field of its class, an entry of its map, its class's method (own class before a
   parent): `{first: 1}.first`, `Deck(3).sort()`
3. the program's own untyped definition, at the arities it takes
4. a used module's word: `use json; parse t`
5. the library word of the value's built-in type: `xs.first`, `x.round`
6. otherwise the error that the word is undefined

A program's definition shadows only its own number of arguments: `first(x) := x * 2; first([5,6,7], 2)` is still the
library's `[5, 6]`.


### return type polymorphism

Thanks to return polymorphism, the concepts of arguments, functions and their return type become unified in a general [[matching]] framework:

A function can have variants that differ only in what they return; the type the caller expects picks one:
```warp
class pdf{body}
class docx{body}
render(text t) as pdf  := pdf("%PDF " + t)
render(text t) as docx := docx("<w:t>" + t)
x = (render "hello") as pdf
docx example = render "hello MS"
```
`as pdf`, a declared variable type, a parameter's type or a declared result is the expected type. Without one, warp
takes the variant that declares no result, if there is one; else the call is refused: "render has several results (pdf,
docx): write (render "hi") as pdf".

The English definition form names the result type after `as`:
```warp
class pdf{body}
to render text as pdf:
 return pdf("%PDF " + text)
(render "hello") as pdf
```

Again using [types as parameter names](inventions).
PS: the [[return]] statement here is superfluous and just for clarification purposes.
