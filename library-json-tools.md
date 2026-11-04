# JSON tools

Tools over JSON values as lib/json reads them: JSON Pointer (RFC 6901), JSON Patch (RFC 6902), JSON Merge Patch (RFC 7396) and a JSON Schema (2020-12) validator; inputs are never changed.

```warp
use json_tools
```

## Examples

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.

```warp
json_pointer_get({users: [{name: "Ada"}, {name: "Alan"}]}, "/users/1/name")
```
→ `Alan`

```warp
json_patch({name: "Ada", tags: ["math"]}, [{op: "add", path: "/tags/-", value: "code"}, {op: "replace", path: "/name", value: "Ada L."}])
```
→ `{name: "Ada L.", tags: ["math", "code"]}`

```warp
json_merge_patch({theme: "light", font: {size: 12}}, {font: {size: 14}, theme: ø})
```
→ `{font: {size: 14}}`

```warp
json_validate({name: "Ada", age: "old"}, {type: "object", required: ["name", "email"], properties: {age: {type: "integer"}}})
```
→ `["(root): missing required property email", "/age: expected integer, got string"]`

Source: [lib/json_tools.warp](https://github.com/pannous/warp/blob/main/lib/json_tools.warp). Back to the [[library reference|library-reference]].
