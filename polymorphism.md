The ability to write code that can operate on different types is called polymorphism.

In dynamic languages you often find beasts such as:
```text
function foo(x)
    if x is Integer
        x + x
    elif x is Float
        x / 2.0
    elif x is String
        length(x)
    else
        1
    end
end
```
This is clearly unidiomatic and should be written as
```text
# not yet: foo of any as the fallback variant
foo of int = it + it
foo of float = it / 2.0
foo of string = its length
foo of any = 1 
```

Functions dispatch on the class of their first argument ([[function#Methods]]): `sort(d:Deck)` and `sort` of lists are one function.
This kind of overloading / polymorphism is called [[multiple dispatch]] if more arguments are involved.
Unlike in object orientated languages multiple dispatch functions can "belong" to multiple objects.

For example a generic function `slice fruit with tool {...}` would live outside the fruit and tool classes and be applicable to both.

One big disadvantage of the functional approach, besides discoverability, is lack of encapsulation and private access. This can be alleviated with modules (in case of Julia)


### return type polymorphism

Thanks to return polymorphism, the concepts of arguments, functions and their return type become unified in a general [[matching]] framework:

```text
# not yet: to … as … definitions
to render text as pdf:
 return createPdf(text)

to render text as docx:
 return createDocx(text)

render "hello" as pdf
type of result == pdf

docx example = render "hello MS"

render "now what"   # error or interactive compiler question: 
# 1. render text as docx or 
# 2. render text as pdf
```

Again using [types as parameter names](inventions).
PS: the [[return]] statement here is superfluous and just for clarification purposes.
