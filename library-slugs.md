# Slugs and case conversions

ASCII folding (with a German ä → ae mode), URL slugs, snake/kebab/camel/pascal/constant case that keeps acronyms whole, word-aware truncation.

```warp
use slugs
```

## Examples

```warp
slugify("Crème Brûlée: A Recipe!")
```
→ `creme-brulee-a-recipe`

```warp
ascii_fold_german("Müller Größe")
```
→ `Mueller Groesse`

```warp
to_snake("HTTPServer")
```
→ `http_server`

```warp
to_camel("parse_url2_text")
```
→ `parseUrl2Text`

```warp
truncate_words("the quick brown fox jumps", 3)
```
→ `the quick brown…`

Source: [lib/slugs.warp](https://github.com/pannous/warp/blob/main/lib/slugs.warp). Back to the [[library reference|library-reference]].
