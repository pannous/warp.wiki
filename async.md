[[rant]]

The async await pattern is cancer:
https://journal.stuffwithstuff.com/2015/02/01/what-color-is-your-function/

Starting an async process belongs on the caller site, note on the callee site!

Correct way of handling [[thread]]s: See [[zig]] and [[go]], hell, even [[Java]]

`go figure()` right
```goable figure (){}; await figure()``` wrong

In the angle language, a concurrent call is created by the [[go]] keyword, whether in a thread or not should be of no concern when writing code! It creates a typed [[task]] object wich can be stopped etc and can be assigned to its value type through auto [[cast]]ing:
```
job=go download url
html=await job
```

Here `await` makes sure the task is started (if it was paused) and waits for its value.
(Decided 2026-10-03: `!` after a function mutates in place and `{…}!` evaluates, so `job!` is not await.)

Implemented (warp, 2026-10-04): a module runs on one thread, so `go f(x)` runs the task to its end where it starts;
`await job` is then its value, and a task auto-casts to its value (`job + 1`). `once job finishes: …` (also `once the
download finishes:` for `go download(url)`) runs at once, the task being done; a handler of a pause or stop
(`on download.stop : …`) never runs and `stop job` / `job.stop()` have nothing to stop: both are warnings (errors under
`use strict`). Real concurrency (threads, or an event loop in the browser) is a later decision.

The `go` keyword implicitly creates [[signal]] handlers which can be listened to via [[once]] etc:
```
once the download finishes:  print "done!"
once the download pauses:  print "holup!"
on download.stop : print "cancelled"
```

See [[evaluation]]
