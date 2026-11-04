# Map helpers

Nested maps: deep merge, paths into nested maps, filtering entries and renaming keys; each gives a new map.

```warp
use map
```

## Examples

```warp
deep_merge({a: 1, b: {c: 2}}, {b: {d: 3}})
```
→ `{a: 1, b: {c: 2, d: 3}}`

```warp
get_path({server: {port: 8080}}, ["server", "port"])
```
→ `8080`

```warp
set_path({server: {port: 8080}}, ["server", "host"], "localhost")
```
→ `{server: {port: 8080, host: "localhost"}}`

```warp
transform_keys({a: 1, b: 2}, k => upper(k))
```
→ `{A: 1, B: 2}`

```warp
filter_entries({a: 1, b: 2, c: 3}, (k, v) => v > 1)
```
→ `{b: 2, c: 3}`

Source: [lib/map.warp](https://github.com/pannous/warp/blob/main/lib/map.warp). Back to the [[library reference|library-reference]].
