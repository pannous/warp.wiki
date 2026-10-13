A functor is a [higher order function](https://en.wikipedia.org/wiki/Higher-order_function) which takes [[code]] [[block]]s ([[closure]]s) or [[function pointer]]s as argument.

They can be [evaluated](evaluation) with () or !

E.g. 
```text
# not yet: map … on … and IF definitions (card functor-definitions)
map function on list := for each l in list: function!(l)
map square on [1 2 3] == [1 4 9]

IF condition:block then:block otherwise:block?
  if(condition()) : then()
  else otherwise()
end

```

redefining if. calling [[optional]] blocks results in nop_ if empty
