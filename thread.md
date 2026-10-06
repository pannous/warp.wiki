[[async]] threading follows the go/zig path to be invoked on the caller side.  
On the callee side, functions are agnostic whether they are called in a synchronous or asynchronous way.  
This way function coloring and the huge syntactic and semantic async/await overhead mess is avoided:

```wasp
shared done = false
go { sleep 1s; print "second"; done = true }
print "first"
last = after done return "third"
print await last or "no third"
```

prints first, second, third. A task works on copies ([[task]]): only `shared` values (and shared arrays) are seen by
every task (decision P106), so `done` is declared shared; `after` on a variable that is not shared is an error.
`cancel last` stops the waiting task, and `await last or "no third"` then gives the fallback:

```wasp
shared done = false
last = after done return "third"
cancel last
print await last or "no third"
```

The `after` keyword creates an (aspect oriented) implicit [[signal]] listener on the variable `done`: a task that
waits until the condition holds, then gives its value. (Write `after (n == 5) return x` with parentheses for now.)

Concurrent or asynchronous [[task]]s can be paused, stopped, etc


Avoiding Function coloring:
https://news.ycombinator.com/item?id=28657358
