# Unicode normalization

The normalization forms NFC, NFD, NFKC, NFKD (UAX #15) and full case folding, Unicode 15.1.

```warp
use unicode
```

## Examples

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.

```warp
nfc(text_of_codepoints([101, 769])) == "é"
```
→ `yes`

```warp
codepoint_numbers(nfd("é"))
```
→ `[101, 769]`

```warp
casefold("Straße") == casefold("STRASSE")
```
→ `yes`

```warp
nfkc("ﬁ ①")
```
→ `fi 1`

Source: [lib/unicode.warp](https://github.com/pannous/warp/blob/main/lib/unicode.warp). Back to the [[library reference|library-reference]].
