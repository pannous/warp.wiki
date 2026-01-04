The `do` keyword evaluates a passive [[data]] [[block]] as [[code]]

```
test: {print "OK"}
do test

test1 := print "OK"
test1 // active, no 'do' required'
```