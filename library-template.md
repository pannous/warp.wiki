# Templates (Mustache)

Mustache templates: interpolation ({{x}} HTML-escaped, {{{x}}} raw), sections, inverted sections, comments, partials and set-delimiter.

```warp
use template
```

## Examples

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.

```warp
mustache("Hello {{name}}!", {name: "Ada"})
```
→ `Hello Ada!`

```warp
mustache("{{#items}}- {{.}}\n{{/items}}", {items: ["milk", "eggs"]})
```
→
```
- milk
- eggs
```

```warp
mustache("{{^items}}nothing to buy{{/items}}", {items: []})
```
→ `nothing to buy`

```warp
mustache("{{x}} vs {{{x}}}", {x: "<b>"})
```
→ `&lt;b&gt; vs <b>`

Source: [lib/template.warp](https://github.com/pannous/warp/blob/main/lib/template.warp). Back to the [[library reference|library-reference]].
