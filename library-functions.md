# Functions over functions

memoize, retry with a doubling delay, throttle and debounce. A function changing a main-level variable needs it declared global.

```warp
use functions
```

## Examples

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.

```warp
global calls = 0
slow(n) := { calls += 1; n * n }
fast = memoize(slow)
[fast(4), fast(4), calls]
```
→ `[16, 16, 1]`

```warp
global tries = 0
flaky() := { tries += 1; if tries < 3 { raise "busy" }; "ok after " + text(tries) }
retry(flaky, 5, 1)
```
→ `ok after 3`

Source: [lib/functions.warp](https://github.com/pannous/warp/blob/main/lib/functions.warp). Back to the [[library reference|library-reference]].
