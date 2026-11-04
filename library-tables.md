# Tables

Text measured as a terminal shows it (wide CJK and emoji count 2) and rows written as aligned plain, box or markdown tables; numbers align right.

```warp
use tables
```

## Examples

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.

```warp
display_width("中文 ok")
```
→ `7`

```warp
table_text([["Ada", 36], ["Alan", 41]], {headers: ["name", "age"]})
```
→
```
name  age
----  ---
Ada    36
Alan   41
```

```warp
table_text([{name: "Ada", age: 36}, {name: "Alan", age: 41}], {style: "box"})
```
→
```
┌──────┬─────┐
│ name │ age │
├──────┼─────┤
│ Ada  │  36 │
│ Alan │  41 │
└──────┴─────┘
```

```warp
truncate_display("a long description", 10)
```
→ `a long de…`

Source: [lib/tables.warp](https://github.com/pannous/warp/blob/main/lib/tables.warp). Back to the [[library reference|library-reference]].
