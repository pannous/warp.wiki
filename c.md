[[rant]] self evident, but has interesting bits if you could cut away the (historical) clutter

using gcc as an extended c compiler without using much of the std library almost has some charm and amazing speed in small projects

## C pointers as handles

A C pointer never reaches warp as an address. It crosses as a handle: a number of the run, the same pointer always
the same number, 0 for NULL. Handles end with the run, and warp frees nothing in C, so close what you open:

```warp
use sqlite3
db = sqlite3_open(":memory:")                        // the sqlite3 ** out-pointer is the result
stmt = sqlite3_prepare_v2(db, "select 1+2, 'warp'", -1)
sqlite3_step(stmt)                                   // 100, a row
sqlite3_column_int(stmt, 0)                          // 3
sqlite3_column_text(stmt, 1)                         // "warp"
sqlite3_finalize(stmt); sqlite3_close(db)
```

- `char *` is a text.
- A `T **` out-pointer is left out of the call and becomes its result; NULL there is an error naming the C status.
- A number that is no handle of this run is an error: `sqlite3_step(42)`.

A warp function passed to C: `c_callback(f, types)` gives a C function pointer that calls f. `types` names each
argument, `"i32"`, `"i64"` or `"handle"`; floats are refused. f's number or yes/no result goes back to C:

```warp
qsort(m, 4, 8, c_callback((a, b) => field_i64(a, 0) - field_i64(b, 0), ["handle", "handle"]))
```