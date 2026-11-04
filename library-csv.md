# CSV

CSV text (RFC 4180) as rows of texts or as maps by the header row, and back; quoted fields keep commas, quotes and line breaks; csv_text ends each line in CRLF.

```warp
use csv
```

## Examples

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.

```warp
csv_rows("name,city\nAda,\"London, UK\"\nAlan,Wilmslow")
```
→ `[["name", "city"], ["Ada", "London, UK"], ["Alan", "Wilmslow"]]`

```warp
csv_maps("name,age\nAda,36\nAlan,41")
```
→ `[{name: "Ada", age: "36"}, {name: "Alan", age: "41"}]`

```warp
csv_text([["name", "note"], ["Ada", "says \"hi\", twice"]])
```
→
```
name,note
Ada,"says ""hi"", twice"
```

Source: [lib/csv.warp](https://github.com/pannous/warp/blob/main/lib/csv.warp). Back to the [[library reference|library-reference]].
