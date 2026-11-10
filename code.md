**Code** is [[data]] that is charged: a program is code, a data file is data. When each part of a program runs, and the
vocabulary (value, charged, uncharged, [[block]], [[closure]]) is specified in [[charged]].

`code e` is a synonym of `block e`: it keeps `e` as a block that a call, `x()`, runs later.

A definition can be written in many notations; after parsing they are identical:
```text
square := it * it
square a number := number times number
to square a number {
    return number times number
}
def square(number x): x * x
(def square (number x) (times x x)) // lispy notation, planned (card lisp-definition)
```

[[Expression]]s can be grouped as normal [[list]]s, however curly braces `{}` are the preferred enclosure.
