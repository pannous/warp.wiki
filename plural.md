angle is plural aware: `for word in text` walks the words of a text, `for line in text` its lines; any other name walks
its characters.
```
text="hi you"
for word in text: print it
```

A singular name (`each friend`) walks the list of its plural (`friends`), and `words of text` calls `words` (module text).
```warp
use text
friends=[james, peter]
print each friend
text="hi you"
print words of text
```

see [[Broadcasting]] and [[Iteration]]
