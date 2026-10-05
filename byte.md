# byte

A byte is nowadays standardized to 8 bit.

In [[string]]s byte length is different to [[char]] length if the string contains unicode characters.

`byte_size(x)` gives the bytes a value takes, `size(x)` and `count(x)` its elements (decision P40):

```wasp
byte_size([1, 2, 3])
```
