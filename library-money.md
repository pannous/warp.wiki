# Money

Exact amounts of an ISO 4217 currency in minor units, never floats: arithmetic that refuses mixed currencies, rounding modes, splitting that always sums back, parsing and formatting in en/de styles.

```warp
use money
```

## Examples

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.

```warp
money_of(12.34, "EUR").text()
```
→ `EUR 12.34`

```warp
(money_of(19.99, "USD") + money_of(5.01, "USD")).text()
```
→ `USD 25.00`

```warp
money_split(money_of(100, "EUR"), 3).map(m => m.text())
```
→ `["EUR 33.34", "EUR 33.33", "EUR 33.33"]`

```warp
money_format(money_parse("€1.234,56"), "en")
```
→ `€1,234.56`

```warp
money_format(money_of(1234.56, "EUR"), "de")
```
→ `1.234,56 €`

```warp
try (money_of(1, "EUR") + money_of(1, "USD")).text() else "refused: two currencies"
```
→ `refused: two currencies`

Source: [lib/money.warp](https://github.com/pannous/warp/blob/main/lib/money.warp). Back to the [[library reference|library-reference]].
